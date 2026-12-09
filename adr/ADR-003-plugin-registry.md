# ADR-003：以"注册表 + 命名约定 + 第三方包发现"作为扩展边界

| 字段     | 值                                                                                                                                                                |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 状态     | 已接受（Accepted），分阶段落地（2025-03 至 2026-09）                                                                                                              |
| 日期     | 关键节点：PR #807（2025-03-10）、#2308（2025-12-03）、#2687（2025-12-24）、#3823（2026-06-19）、#4541（2026-09-01）                                               |
| 决策范围 | 所有 `--*.type` CLI、策略/机器人/遥操作/相机/环境/数据集后端的扩展方式、第三方包生态                                                                              |
| 相关决策 | 是 [ADR-002](./ADR-002-processor-pipeline.md) 注册表模式在更大范围的应用；与 [ADR-001](./ADR-001-dataset-v3-format.md) 的 storage reader 注册表同源               |
| 证据     | `src/lerobot/configs/policies.py`、`policies/factory.py`、`utils/import_utils.py`、`datasets/storage.py`、`envs/configs.py`、`docs/source/third_party_robots.mdx` |

---

## 1. 背景

### 1.1 规模压力

截至本地快照（`83a9ac3d8`，2026-12-08），主库已经包含：

| 类别            | 数量                                                                             |
|-----------------|----------------------------------------------------------------------------------|
| 策略目录        | 32 个（31 个 `@PreTrainedConfig.register_subclass` 注册项，`common` 为共享代码） |
| 机器人目录      | 15 个                                                                            |
| 遥操作目录      | 15 个                                                                            |
| 仿真集成        | 11 个（`sim/integrations/*.py`）                                                 |
| optional extras | 86 个                                                                            |
| Python 文件     | 693 个，约 22.1 万行                                                             |

如果每个新策略/新硬件都必须合并进主库，维护成本会随生态线性增长；如果要求第三方 fork 主库，又会造成版本分裂——PR
#2308 的原话是：

> "It will promote sharing policies without having to fork LeRobot and become incompatible with the
> ecosystem in a few weeks. It is also easier to maintain policies externally instead of cluttering
> the default policies of LeRobot."

### 1.2 已有的分散注册点

在形成统一模式之前，LeRobot 已经有多种"可选项"：

- 策略：`--policy.type=act|diffusion|pi0|...`
- 机器人：`--robot.type=so101_follower|koch_follower|...`
- 遥操作：`--teleop.type=so101_leader|gamepad|...`
- 相机：`--robot.cameras.*.type=opencv|realsense|zmq`
- 环境：`--env.type=libero|metaworld|...`
- 数据集后端：默认 `lerobot`，可选 `lance`
- rollout 策略：`--strategy.type=base|sentry|highlight|episodic|dagger`

这些入口如果没有统一机制，会各自长出一套 if/elif 映射表，且第三方无法插入。ADR 的核心问题是：**如何让"
新增一种 X"不需要改核心代码，同时保持 CLI、类型检查、文档和错误信息可用？**

---

## 2. 驱动力（质量属性）

| 质量属性 | 目标                               | 实现                                                    |
|----------|------------------------------------|---------------------------------------------------------|
| 可扩展性 | 新增策略/机器人/环境不改核心       | `ChoiceRegistry` + `register_subclass`                  |
| 可发现性 | 用户只需 `pip install`，无需改配置 | `importlib.metadata` 扫描包名前缀                       |
| 懒加载   | 未安装的重依赖不阻塞 import        | 工厂在调用时 import；`TYPE_CHECKING` 守卫               |
| 类型安全 | 配置字段有静态类型                 | dataclass + `mypy`（`pyproject.toml` 的 `[tool.mypy]`） |
| 一致性   | 所有扩展点用同一套约定             | `configuration_*` → `modeling_*` → `<Name>Policy`       |
| 隔离性   | 第三方依赖不污染 base install      | 每个插件自带依赖；主库只留接口                          |
| 可诊断   | 注册名冲突/缺失有清晰错误          | `get_known_choices()`、`ValueError` 列出可用项          |

---

## 3. 选项

### 选项 A：所有扩展都进主库

- **优点**：版本一致；发现性最好；测试/文档集中。
- **缺点**：维护爆炸；依赖冲突；CI 时间不可控；社区 PR 质量参差。
- **结论**：与 32 策略 / 15 机器人的规模不兼容。

### 选项 B：显式 entry points 注册（标准 Python 打包机制）

- **优点**：标准、可静态检查、无魔法。
- **缺点**：需要在 `pyproject.toml` 声明 entry
  point；用户/插件作者要理解打包；对"复制一个目录就能用"的开发体验不友好；`draccus` 的 CLI 多态仍需一个注册表。
- **结论**：作为补充手段，而不是主机制。

### 选项 C：注册表 + 命名约定 + 包名前缀自动发现（选中）

- **核心**：
    1. 配置类继承 `draccus.ChoiceRegistry`，用 `@register_subclass("name")` 注册；
    2. 工厂按命名约定从 `configuration_x` 找到 `modeling_x` 中的 `<X>Policy`；
    3. 安装的第三方包若以 `lerobot_policy_` / `lerobot_robot_` / `lerobot_camera_` /
       `lerobot_teleoperator_` / `lerobot_env_` / `lerobot_strategy_` 开头，CLI 启动时自动 import。
- **优点**：零配置发现；与 `draccus` CLI 天然契合；懒加载；插件可以独立发版。
- **缺点**：约定即契约；自动 import 有安全/启动开销；错误信息依赖约定。

### 选项 D：进程/容器隔离的插件（服务化）

- **优点**：依赖/安全隔离最彻底；可独立扩缩容。
- **缺点**：对"一个 Python 库"的定位过重；调试/部署复杂；实时控制环不适合跨进程调用每个 step。
- **结论**：只在 `env_server` / `policy_server` 这类**可选服务边界**使用，不作为通用扩展机制。

### 选项对比

| 维度       | A 全 in-tree | B entry points | C 注册表+约定     | D 进程隔离 |
|------------|--------------|----------------|-------------------|------------|
| 扩展成本   | 高（PR）     | 中             | 低（装包即用）    | 高（部署） |
| 版本一致性 | 好           | 中             | 中                | 差         |
| 依赖隔离   | 差           | 好             | 好                | 最好       |
| 发现性     | 好           | 中             | 好                | 差         |
| 安全       | 好           | 好             | 差（自动 import） | 最好       |
| 实时性     | 好           | 好             | 好                | 差         |

---

## 4. 决定

### 4.1 统一注册表：`draccus.ChoiceRegistry`

所有"可选项"的配置基类都继承 `ChoiceRegistry`：

```python
@dataclass
class PreTrainedConfig(draccus.ChoiceRegistry, HubMixin, abc.ABC):
    ...
```

具体实现用装饰器注册：

```python
@PreTrainedConfig.register_subclass("act")
@dataclass
class ACTConfig(PreTrainedConfig):
    ...
```

于是 CLI 的 `--policy.type=act` 直接映射到 `ACTConfig`；机器人、环境、rollout 策略、奖励模型同理。

已验证的注册点：

| 基类                    | 文件                      | 作用          |
|-------------------------|---------------------------|---------------|
| `PreTrainedConfig`      | `configs/policies.py`     | 策略          |
| `RobotConfig`           | `robots/config.py`        | 机器人        |
| `TeleoperatorConfig`    | `teleoperators/config.py` | 遥操作        |
| `CameraConfig`          | `cameras/config.py`       | 相机          |
| `EnvConfig`             | `envs/configs.py`         | 仿真/基准环境 |
| `RolloutStrategyConfig` | `rollout/configs.py`      | 部署策略      |
| `RewardModelConfig`     | `configs/rewards.py`      | 奖励模型      |

### 4.2 命名约定：工厂不维护映射表

`src/lerobot/policies/factory.py::get_policy_class` 的解析规则：

1. 从 `PreTrainedConfig.get_known_choices()` 确认名字已注册；
2. 取配置类名，去掉 `Config` 后缀（`DiffusionConfig` → `Diffusion`）；
3. 找到同目录的 `modeling_*` 模块（`configuration_*` 的同级模块）；
4. 取 `<Name>Policy` 类（`DiffusionPolicy`）；
5. 全过程懒 import，重依赖不进入 base import 路径。

这套约定的好处是：**新增策略只需放两个文件并按名字命名，不需要改工厂**。代价是命名本身成为
API：改类名/模块名会破坏加载。

### 4.3 第三方包自动发现

`src/lerobot/utils/import_utils.py::register_third_party_plugins()`：

```python
prefixes = (
    "lerobot_robot_",
    "lerobot_camera_",
    "lerobot_teleoperator_",
    "lerobot_policy_",
    "lerobot_env_",
    "lerobot_strategy_",
)
for dist in importlib.metadata.distributions():
    dist_name = dist.metadata.get("Name")
    if dist_name.startswith(prefixes):
        importlib.import_module(dist_name)
```

调用点遍布 CLI 入口（`lerobot_record`、`lerobot_train`、`lerobot_eval`、`lerobot_rollout`、
`lerobot_teleoperate`、`lerobot_calibrate`、`lerobot_replay`、`lerobot_policy_server`
等），确保"装包即注册"。

用户视角：

```bash
pip install lerobot_policy_mypolicy
lerobot-train --policy.type=mypolicy --env.type=pusht
```

### 4.4 数据集后端注册表：延迟 import 的变体

`src/lerobot/datasets/storage.py`：

```python
DEFAULT_STORAGE_FORMAT = "lerobot"


def register_dataset_reader(storage_format: str, module: str) -> None:
    ...


register_dataset_reader("lance", "lerobot.datasets.lance_backend")
```

PR #4541 明确说明：**用模块字符串注册而不是装饰器**，是为了避免 import
时就加载可选依赖（LanceDB）。这是"注册表 + 懒加载"在数据后端上的具体化。

### 4.5 环境扩展：`EnvConfig` 子类 + EnvHub

- 内置环境：`@EnvConfig.register_subclass("libero")`、`"metaworld"`、`"robocasa"`、`"vlabench"`、
  `"robotwin"` 等。
- 外部环境：EnvHub 仓库提供 `env.py`，可以定义 `env_fns` 或 `vector_env_fns`；用
  `--env.type=envhub --env.hub_path=my-org/my-env` 加载。
- 第三方环境插件：PR #3823 让 `lerobot_env_*` 包也能被自动发现。

### 4.6 处理器注册表

`ProcessorStepRegistry` 让 pipeline 序列化时只保存 step 名字与参数，加载时按名字重建。这使
`policy_preprocessor.json` 可以跨环境移植，也允许第三方提供自定义 step（需 `trust_remote_code`
显式同意，PR #5384）。

---

## 5. 实现映射

| 文件/模块                                 | 作用                                                          |
|-------------------------------------------|---------------------------------------------------------------|
| `src/lerobot/configs/policies.py`         | `PreTrainedConfig(ChoiceRegistry)`；31 个策略注册             |
| `src/lerobot/policies/factory.py`         | `get_policy_class`、`make_policy`、`make_pre_post_processors` |
| `src/lerobot/robots/config.py`            | `RobotConfig(ChoiceRegistry)`                                 |
| `src/lerobot/envs/configs.py`             | `EnvConfig(ChoiceRegistry)`；11+ 内置环境                     |
| `src/lerobot/rollout/configs.py`          | `RolloutStrategyConfig(ChoiceRegistry)`                       |
| `src/lerobot/configs/rewards.py`          | `RewardModelConfig(ChoiceRegistry)`                           |
| `src/lerobot/utils/import_utils.py`       | `register_third_party_plugins`；`require_package`；可用性标志 |
| `src/lerobot/datasets/storage.py`         | `register_dataset_reader`、`make_dataset_reader`              |
| `src/lerobot/processor/pipeline.py`       | `ProcessorStepRegistry`                                       |
| `docs/source/bring_your_own_policies.mdx` | 插件策略指南                                                  |
| `docs/source/third_party_robots.mdx`      | 第三方硬件列表与安装方式                                      |
| `docs/source/envhub.mdx`                  | 外部环境分发                                                  |

---

## 6. 后果

### 6.1 正面

- **生态杠杆**：第三方硬件/策略/环境不需要 fork 主库，也不会与主库版本脱节。
- **主库可控**：核心团队决定哪些进 in-tree；长尾交给社区。
- **依赖隔离**：插件自带依赖，主库 base install 保持轻量（与决策四相互支撑）。
- **懒加载**：`get_policy_class` 在调用时才 import `modeling_*`，未安装的策略依赖不会阻塞
  `lerobot-info` 之类的轻命令。
- **CLI 一致**：所有扩展共享 `--*.type` 语法与 `draccus` 解析，用户学习一次即可。

### 6.2 负面

- **命名即契约**：类名、模块名、`name` 属性、注册名必须一致；重命名会破坏 checkpoint 加载与用户命令。
- **自动 import 的安全面**：任何以 `lerobot_*_` 开头的已安装包都会在 CLI 启动时被执行。
  `trust_remote_code` 只覆盖 Hub 上的自定义代码，不覆盖本地已安装插件。
- **启动开销**：`importlib.metadata.distributions()` 扫描全部已安装包；插件多时 CLI 启动变慢。
- **错误信息依赖约定**：配置类没按 `<Name>Config` 命名、modeling 模块不在同级、类名不是 `<Name>Policy`
  ，都会得到"找不到"的错误，需要读文档才能修。
- **版本矩阵**：插件要跟随 `PreTrainedConfig`、`ProcessorStep`、`EnvConfig` 的接口变化；主库的 breaking
  change 会外溢。
- **测试困难**：主库 CI 不能覆盖第三方插件；只能靠契约测试与文档。

### 6.3 安全边界

- `register_third_party_plugins` 的自动 import 是**设计上的信任决策**：安装即信任。
- Hub checkpoint 的自定义 processor/tokenizer 需要 `trust_remote_code: true`（PR #5384），且该同意不会被
  checkpoint 继承。
- 远程推理的 admission 会校验协议/能力/schema，但不能阻止恶意插件在本地执行代码。

---

## 7. 验证

- **PR #807**：外部插件配置 dataclass 支持，证明 `ChoiceRegistry` 可以跨包工作。
- **PR #2308**：策略插件端到端验证——用 `lerobot_policy_ditflow` 在 pusht 与 Franka FR3 上训练/评估。
- **PR #2687**：改用 `importlib.metadata`，支持 PEP 660 editable install；说明插件发现必须覆盖开发态。
- **PR #3823**：第三方环境插件发现。
- **PR #4541**：数据集 reader 注册表，配套测试保证重复注册/未知格式的报错。
- **文档**：`third_party_robots.mdx` 列出大量社区插件；`bring_your_own_policies.mdx` 给出两条路径与模板。
- **类型检查**：`mypy` 覆盖 `src/lerobot`（排除 vendored 模型与生成的 protobuf），保证配置字段的静态类型。

---

## 8. 什么情况下会推翻它

| 触发条件                                                 | 可能的替代                                                             |
|----------------------------------------------------------|------------------------------------------------------------------------|
| 出现恶意插件/供应链安全事件                              | 改为显式白名单或 entry points + 签名验证；自动 import 退化为 opt-in    |
| 插件数量导致 CLI 启动不可接受                            | 改为按需发现（只扫描与当前命令相关的类别）；或缓存注册表               |
| Python 打包标准演进（PEP 621 entry points 足够表达多态） | 用标准 entry points 替代前缀扫描；保留 `ChoiceRegistry` 作为运行时索引 |
| 主库接口破坏频率过高，插件生态无法跟随                   | 冻结扩展接口 + 语义化版本；或提供兼容层/适配器                         |
| 需要强隔离（不同插件依赖冲突）                           | 每个插件独立进程/容器；`env_server` 模式推广到更多扩展点               |
| 类型系统要求更强约束（如 Rust/WASM 插件）                | 定义 IDL/schema，插件跨语言实现；Python 只做编排                       |

**判断**：注册表 + 约定的方向不会变，因为它是 32 策略/15 机器人/86 extras 能共存的前提；可能变的是
**发现方式**（自动 → 显式）和**隔离级别**（进程内 → 进程/容器）。

---

## 9. 参考

- PR #807 "feat: add support for external plugin config
  dataclasses"：<https://github.com/huggingface/lerobot/pull/807>
- PR #2308 "feat(policies): Allow users to register 3rd party
  policies"：<https://github.com/huggingface/lerobot/pull/2308>
- PR #2687 "fix: use importlib.metadata for plugin discovery to support PEP
  660"：<https://github.com/huggingface/lerobot/pull/2687>
- PR #3823 "Add third-party env plugin
  discovery"：<https://github.com/huggingface/lerobot/pull/3823>
- PR #4541 "add dataset reader registry for storage
  backends"：<https://github.com/huggingface/lerobot/pull/4541>
- `docs/source/bring_your_own_policies.mdx`
- `docs/source/third_party_robots.mdx`
- `src/lerobot/policies/factory.py`、`src/lerobot/utils/import_utils.py`
