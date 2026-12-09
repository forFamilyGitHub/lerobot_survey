# ADR-002：把归一化与数据变换从策略权重中剥离为 Processor Pipeline

| 字段     | 值                                                                                                                                         |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------|
| 状态     | 已接受（Accepted），自 `lerobot 0.4.0` 起生效                                                                                              |
| 日期     | 2025-09-18 合并（PR #1452，2025-07-07 创建）                                                                                               |
| 决策范围 | `src/lerobot/processor/`、所有策略的训练/推理入口、checkpoint 格式、Hub 上的模型 artifacts                                                 |
| 相关决策 | 与 [ADR-001](./ADR-001-dataset-v3-format.md) 同属 v0.4.0 契约重构；是 [ADR-003](./ADR-003-plugin-registry.md) 注册表模式在数据变换上的应用 |
| 证据     | 提交 `78b866116`；PR #1452；`docs/source/introduction_processors.mdx`；`docs/source/backwardcomp.mdx`；`src/lerobot/processor/`            |

---

## 1. 背景

### 1.1 问题陈述

在 PR #1452 之前，LeRobot 的策略把归一化层**嵌在模型权重里**：

```text
policy state_dict:
  normalize_inputs.observation.state.mean
  normalize_inputs.observation.state.std
  normalize_inputs.action.mean
  normalize_inputs.action.std
  ...
```

这带来四个连锁问题：

1. **checkpoint 与数据统计绑定**。模型权重里带着训练集的 mean/std；换一批数据微调、换一个机器人、换一套相机，都要动权重。
2. **跨本体复用困难**。不同机器人关节顺序、单位、动作空间（关节位置 vs 末端位姿）不同；归一化层在权重里，无法在加载后替换。
3. **训练与部署容易不一致**。预处理逻辑分散在每个策略的 `forward` / `select_action`
   里，录制、训练、评估、rollout 各自实现一遍，容易出现"训练时这样归一化、部署时那样归一化"。
4. **Hub artifacts 不干净**。模型权重混入非学习参数；`from_pretrained` 无法只加载"纯模型"。

PR #1452 的原话：

> "This PR introduces a fundamental architectural shift in LeRobot by implementing a modular
> **processor pipeline system** that decouples data transformations from model logic."

### 1.2 为什么不是"小修小补"

把归一化从模型里挪出来，看似只是重构，实际上会改变：

- **checkpoint 的内容**（多出 preprocessor/postprocessor artifacts）；
- **加载 API**（`from_pretrained` 之后还要加载 pipeline）；
- **训练入口**（`lerobot-train` 必须先构造 pipeline）；
- **部署入口**（`lerobot-rollout` / `lerobot-eval` / policy server 都要加载并执行 pipeline）；
- **Hub 上旧模型的可用性**（需要迁移脚本）。

因此它是一次**契约级**决策，而不是实现细节。

---

## 2. 驱动力（质量属性）

| 质量属性 | 目标                         | 实现方式                                                            |
|----------|------------------------------|---------------------------------------------------------------------|
| 可组合性 | 变换步骤可插拔、可重排       | `ProcessorStep` + `DataProcessorPipeline`                           |
| 可复用   | 同一套变换服务训练/评估/部署 | `PolicyProcessorPipeline` 随 checkpoint 保存                        |
| 跨本体   | 机器人差异在 pipeline 里吸收 | `RobotProcessorPipeline`、`rename_map`、`JointReorderProcessorStep` |
| 可测试   | 每一步可单独测试             | `ProcessorStep` 是纯函数式 `EnvTransition -> EnvTransition`         |
| 可诊断   | 能逐步调试 pipeline          | `docs/source/debug_processor_pipeline.mdx`；hooks/step-through      |
| 可移植   | 旧 checkpoint 有迁移路径     | `migrate_policy_normalization.py`                                   |
| 性能     | 不显著拖慢控制环             | 步骤轻量；设备放置/批处理集中；可选 `torch.compile`                 |

---

## 3. 选项

### 选项 A：保留模型内归一化（现状）

- **优点**：实现简单；一个 checkpoint 自包含；推理调用最短。
- **缺点**：跨本体复用难；训练/部署易漂移；权重不纯；无法在不改权重的情况下替换统计量。
- **结论**：与"共享模型、跨硬件复用"目标冲突。

### 选项 B：每个策略自带 `preprocess()` / `postprocess()` 方法

- **优点**：比嵌在权重里灵活；策略作者可控。
- **缺点**：30+ 策略各写一套，重复且不一致；无法统一序列化；第三方策略难以复用；测试矩阵爆炸。
- **结论**：只是把耦合从权重挪到代码，没有解决一致性问题。

### 选项 C：在数据集层做归一化

- **优点**：训练时数据已是模型输入；部署时仍需反归一化。
- **缺点**：数据集要保存"为哪个模型归一化"的语义；同一数据集服务多个策略时冲突；部署侧仍需要一套逻辑。
- **结论**：把问题推到数据层，部署侧依旧分裂。

### 选项 D：统一 Processor Pipeline（选中）

- **核心**：`ProcessorStep` 原子变换 + `DataProcessorPipeline[TIn, TOut]` 串联 + `EnvTransition`
  统一容器；pipeline 作为独立 artifact 随 checkpoint 保存。
- **优点**：训练/部署共用同一实现；策略只关心纯张量到张量的映射；跨本体差异被显式建模；可测试、可调试、可组合。
- **缺点**：见"后果"。

### 选项 E：用框架级 hook（如 PyTorch forward pre-hook）

- **优点**：不引入新抽象；与模型生命周期绑定。
- **缺点**：hook 难以序列化成可移植 artifact；无法表达机器人侧的动作转换；调试困难；与 Hugging Face Hub
  的 artifacts 模型不匹配。
- **结论**：适合研究脚本，不适合作为库契约。

### 选项对比

| 维度          | A 模型内 | B 策略方法 | C 数据层 | D Pipeline | E Hook |
|---------------|----------|------------|----------|------------|--------|
| 跨本体复用    | 差       | 中         | 差       | 好         | 差     |
| 训练/部署一致 | 中       | 差         | 中       | 好         | 中     |
| 可序列化      | 好       | 差         | 中       | 好         | 差     |
| 可测试        | 差       | 中         | 中       | 好         | 差     |
| 第三方可扩展  | 差       | 中         | 差       | 好         | 中     |
| 迁移成本      | 0        | 中         | 高       | 高         | 中     |

---

## 4. 决定

### 4.1 核心抽象

1. **`EnvTransition`**：贯穿所有 pipeline 的 TypedDict，字段为
   `observation`、`action`、`prediction`、`reward`、`done`、`truncated`、`info`、`complementary_data`。
   `complementary_data` 承载 `task`、`index`、`episode_index`、`frame_index`、padding
   标志等非模型输入但流程需要的元数据。
2. **`ProcessorStep`**：抽象基类，两个必需方法：
    - `__call__(transition) -> transition`：实际变换；
    - `transform_features(features)`：声明输入/输出特征形状与类型的变化，供 pipeline 做契约校验。
3. **`DataProcessorPipeline[TInput, TOutput]`**：泛型编排器，持有有序 `steps`，支持序列化到 Hub。
4. **两个参数化别名**（同一泛型类的不同实例，不是子类）：
    - `RobotProcessorPipeline[RobotAction, RobotAction]`：处理**未批处理**的机器人数据（
      `dict[str, Any]`），用于实时控制；
    - `PolicyProcessorPipeline[dict, dict]`：处理**批处理**的张量（`dict[str, Any]`），用于训练/推理。
5. **`ProcessorStepRegistry`**：按名字注册 step，序列化时只存名字与参数，加载时重建。

### 4.2 典型 pipeline

**策略侧（PolicyProcessorPipeline）**：

```text
raw batch
  → rename / key mapping
  → image crop/resize
  → tokenizer（语言指令）
  → normalizer（用 dataset stats 或 checkpoint stats）
  → device placement
  → batch 组装
  → policy.forward / select_action
  → unnormalizer
  → relative→absolute action（若策略输出相对动作）
  → postprocess（裁剪、限幅、gripper 处理）
```

**机器人侧（RobotProcessorPipeline）**：

```text
robot.get_observation()
  → rename（相机名/关节名映射）
  → joint reorder
  → hold uncommanded joints
  → observation → policy 输入
  ...
policy action
  → absolute/relative 转换
  → joint affine（单位/方向）
  → robot.send_action()
```

### 4.3 checkpoint artifacts

训练保存时，除了模型权重，还写出：

- `policy_preprocessor.json`
- `policy_postprocessor.json`

（常量定义在 `src/lerobot/utils/constants.py`：
`POLICY_PREPROCESSOR_DEFAULT_NAME = "policy_preprocessor"`。）

加载时：

```python
policy = make_policy(config, ds_meta=dataset.meta)
preprocessor, postprocessor = make_pre_post_processors(
    policy_cfg=config,
    pretrained_path="hf_user/model",
    dataset_stats=dataset.meta.stats,
)
batch = preprocessor(raw_batch)
action = policy.select_action(batch)
action = postprocessor(action)
```

`make_pre_post_processors` 会优先加载 checkpoint 里保存的 pipeline；若不存在，则按策略配置与数据集统计构造默认
pipeline。

### 4.4 迁移

`src/lerobot/processor/migrate_policy_normalization.py`：

1. 从旧权重中提取 `normalize_inputs.*` / `normalize_outputs.*` 统计量；
2. 构造外部 preprocessor/postprocessor pipeline；
3. 从权重中删除归一化层；
4. 保存"干净模型 + pipeline"；
5. 可 `--push-to-hub --branch migrated` 发布迁移分支。

---

## 5. 实现映射

| 文件/模块                                               | 作用                                                                            |
|---------------------------------------------------------|---------------------------------------------------------------------------------|
| `src/lerobot/processor/converters.py`                   | `EnvTransition` 与 batch/observation/action 的互转                              |
| `src/lerobot/processor/pipeline.py`                     | `ProcessorStepRegistry`、`DataProcessorPipeline`、序列化                        |
| `src/lerobot/processor/normalize_processor.py`          | `NormalizerProcessorStep` / `UnnormalizerProcessorStep`                         |
| `src/lerobot/processor/device_processor.py`             | 设备放置                                                                        |
| `src/lerobot/processor/tokenizer_processor.py`          | 语言 tokenize                                                                   |
| `src/lerobot/processor/rename_processor.py`             | 相机/关节重命名（跨数据集复用）                                                 |
| `src/lerobot/processor/joint_reorder_processor.py`      | 关节顺序重排（PR #5446）                                                        |
| `src/lerobot/processor/joint_affine_processor.py`       | 单位/方向仿射变换（PR #5480）                                                   |
| `src/lerobot/processor/relative_action_processor.py`    | 相对/绝对动作互转                                                               |
| `src/lerobot/processor/hold_joints_processor.py`        | 未命令关节保持                                                                  |
| `src/lerobot/policies/factory.py`                       | `make_pre_post_processors`：优先加载 checkpoint 的 pipeline，否则按策略配置构造 |
| `src/lerobot/processor/factory.py`                      | 默认 pipeline 构造、`load_pretrained_policy_processors`                         |
| `src/lerobot/lerobot_types.py`                          | `EnvTransition` TypedDict、`TransitionKey`、`PolicyOutput`                      |
| `src/lerobot/processor/migrate_policy_normalization.py` | 旧 checkpoint 迁移                                                              |
| `docs/source/introduction_processors.mdx`               | 概念与用法                                                                      |
| `docs/source/debug_processor_pipeline.mdx`              | 调试方法                                                                        |
| `docs/source/implement_your_own_processor.mdx`          | 自定义 step 指南                                                                |

---

## 6. 后果

### 6.1 正面

- **训练/部署一致**：同一份 pipeline 在 `lerobot-train`、`lerobot-eval`、`lerobot-rollout`、policy
  server 中复用，消除"两套预处理"。
- **模型权重纯净**：`PreTrainedPolicy` 只含可学习参数；归一化统计可以按数据替换。
- **跨本体能力**：`rename_map`、`JointReorder`、`JointAffine`、`RelativeActions` 等 step
  让同一个策略适配不同相机名/关节顺序/单位。
- **可测试性**：每个 step 是纯变换，可单测；pipeline 可逐步断言。
- **可扩展性**：第三方策略只需提供 `make_<name>_pre_post_processors` 工厂，不必改核心。
- **Hub 生态**：checkpoint 变成"模型 + 可读的 JSON pipeline"，用户能直接看到预处理配置。

### 6.2 负面

- **破坏性变更**：PR #1452 明确标注 breaking；旧模型必须迁移，否则加载后归一化缺失，输出错误。
- **artifact 数量增加**：一个模型从 1 份权重变成"权重 + 2 份 pipeline 配置"；版本/一致性要一起管理。
- **调用链变长**：`preprocessor → policy → postprocessor` 三步，调试时要理解每一步；对实时控制环是额外
  Python 开销。
- **序列化兼容**：step 的类名/参数变化会影响旧 JSON 的反序列化；需要 registry + 版本策略。
- **训练/部署必须严格同构**：如果部署端用了不同的 dataset stats 或漏了某个
  step，模型不会报错，只会表现变差——这是"静默错误"风险。
- **学习成本**：新贡献者要理解 `EnvTransition`、两类 pipeline、`transform_features` 契约。

### 6.3 对性能的影响

- 每个控制 tick 多了一层 Python 函数调用与字典操作；对于 30 FPS（33 ms/tick）通常可接受，但在高频/低延迟场景需要
  profile。
- 设备放置与 batch 组装集中后，反而减少了重复的 `.to(device)` 调用。
- `torch.compile`/图模式目前主要作用于策略内部，不覆盖整个 pipeline；这是后续优化点。

---

## 7. 验证

- **PR #1452 自带**：30+ 注册 processor；覆盖归一化、tokenize、设备放置、批处理、动作空间转换；类型安全
  pipeline；feature contract；debug hooks。
- **迁移脚本测试**：对旧 checkpoint 执行迁移后，输出与旧实现对齐。
- **向后兼容文档**：`docs/source/backwardcomp.mdx` 专门记录 PR #1452 的前后对比与迁移步骤。
- **端到端**：`lerobot-train` / `lerobot-eval` / `lerobot-rollout` 全部改为走 pipeline；CI 有对应测试。
- **后续验证**：PR #5384（加载自定义 processor 需显式 `trust_remote_code`）、#5452（Hub artifact
  文件名后缀匹配）、#4856（设备索引在序列化后保留）都是该契约的边界修补。

---

## 8. 什么情况下会推翻它

| 触发条件                                                                    | 可能的替代                                                                      |
|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `torch.compile` / `torch.export` 要求端到端图融合，Python pipeline 成为瓶颈 | 把常用 step 融合进模型（编译期常量折叠），pipeline 退化为"编译前的图构建器"     |
| 生态（OpenPI、GR00T、RT-2 等）统一把归一化放回权重，且互操作要求如此        | 提供"融合模式"：pipeline 在导出时折叠进权重，保留开发期可组合性                 |
| step 数量爆炸导致序列化/版本管理不可维护                                    | 引入 pipeline schema 版本 + 迁移器；或改用声明式配置（YAML）而非 Python step 链 |
| 跨本体差异被新的统一动作空间标准消除                                        | 简化 pipeline，保留少量必要 step（rename/device/normalize）                     |
| 性能要求变成硬实时                                                          | 把 pipeline 下沉到 C++/Rust 或编译图；Python 只做配置                           |

**判断**：只要"模型权重与数据变换解耦"这个收益仍成立，pipeline 抽象不会回退；可能变的是**执行方式**（从
Python 链变成编译图）和**序列化格式**。

---

## 9. 参考

- PR #1452 "feat(processors): use pipelines across the
  codebase"：<https://github.com/huggingface/lerobot/pull/1452>
- `docs/source/introduction_processors.mdx`
- `docs/source/backwardcomp.mdx`（Policy Normalization Migration 一节）
- `docs/source/implement_your_own_processor.mdx`
- `docs/source/debug_processor_pipeline.mdx`
- 提交 `78b866116`（#1452）、`b07adcc5e`（#5480）、`b13b95255`（#5446）、`039e05183`（#5384）
