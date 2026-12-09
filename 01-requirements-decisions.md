# 一、关键需求决策分析

> 证据基线：本地仓库 `huggingface/lerobot`，HEAD `83a9ac3d8`（2026-12-08），版本 `0.7.1`。
> "PR #xxxx"可通过 `gh pr view <号>` 复核；"提交"给出短哈希。
> 文中用【证据】标注可直接核对的事实，用【推断】标注基于事实的分析判断。

---

## 0. 分析框架与项目画像

### 0.1 分析框架

对每条决策回答五个问题：

1. **约束**：项目当时面对的技术、人力、生态与兼容性约束是什么？
2. **备选**：被认真考虑过的其他路线是什么（包括"什么都不做"）？
3. **选择**：为什么选这条；它服务了哪个更高层的目标？
4. **代价**：为这个选择付出了什么，代价由谁承担？
5. **冲突**：哪些干系人的诉求被牺牲或推迟？他们后来如何被安抚/补偿？

LeRobot 的高层目标由 README 明确定义：

> "LeRobot aims to provide models, datasets, and tools for real-world robotics in PyTorch. The goal
> is to lower the barrier to entry so that everyone can contribute to and benefit from shared
> datasets and pretrained models."

这句话里有三个关键词，后面五条决策都是它们的投影：**real-world**（真机优先）、**shared**（统一契约）、
**everyone**（低门槛 + 可扩展）。

### 0.2 项目画像（用于判断"大规模"）

| 维度         | 数据                                                                                                           | 来源                               |
|--------------|----------------------------------------------------------------------------------------------------------------|------------------------------------|
| 社区规模     | 29,336 stars；6,220 forks；1,083 open issues                                                                   | `gh api repos/huggingface/lerobot` |
| 历史长度     | 首次提交 2024-01-26；当前 2026-12-09                                                                           | `git log --reverse`                |
| 提交量       | 2,014 commits（单分支 HEAD 可达）                                                                              | `git rev-list --count HEAD`        |
| 代码规模     | `src/lerobot` 693 个 Python 文件，约 221,243 行                                                                | `find` + `wc -l`                   |
| 模块规模     | 32 个策略目录；15 个机器人；15 个遥操作；11 个仿真集成                                                         | `ls -d`                            |
| 打包复杂度   | 86 个 optional extras；23 个 CLI 入口                                                                          | `pyproject.toml`                   |
| 文档规模     | `docs/source` 126 个 `.mdx/.md`                                                                                | `ls`                               |
| 发布节奏     | v0.3.2 (2025-08) → v0.4.0 (2025-10) → v0.5.0 (2026-03) → v0.6.0 (2026-07) → v0.7.0 (2026-11)                   | `gh release list`                  |
| 维护者集中度 | 前 5 贡献者约 1,000 commits（Steven Palma 394、Simon Alibert 224、Alexander Soare 198、Cadene 140、Pepijn 98） | `git shortlog -sn`                 |

【推断】这是一个典型的"**强核心 + 宽生态**"项目：核心团队集中度高（前 5
人约一半提交），但外部贡献者数量多、硬件/策略长尾极宽。这解释了为什么它的架构决策反复围绕"如何让外部扩展不拖垮核心"展开。

### 0.3 非目标清单（"不做什么"）

把散落在文档里的非目标集中起来，能更清楚地看出取舍边界：

| 非目标                   | 证据                                                                                                                                                     |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 不做硬实时控制器         | `src/lerobot/remote_inference/README.md`：*"It is not a hard-real-time controller"*                                                                      |
| 不做自研物理引擎         | `docs/source/simulation.mdx`：*"A simulator in LeRobot is a Gymnasium environment that follows LeRobot's conventions"*；仿真以 `sim/integrations/*` 适配 |
| 不做多租户模型服务       | `remote_inference/README.md`：并发模型共享、batch serving、公共多租户托管均列为未实现                                                                    |
| 不要求用户 fork 才能扩展 | PR #2308：插件策略的动机                                                                                                                                 |
| 不把所有硬件都收进主库   | `CONTRIBUTING.md`：新硬件"usually work best as a standalone plugin package"                                                                              |
| 不保留无限向后兼容       | `docs/source/backwardcomp.mdx` 记录多轮 breaking change；项目仍标记 Alpha                                                                                |
| 不绑定 ROS/ROS 2         | `pyproject.toml` 无 ROS 依赖；技术栈为 Python + PyTorch；README 强调 Python-native                                                                       |
| 不把仿真器依赖装进 base  | `docs/source/installation.mdx`：仿真器走各自 extra 或 env server 镜像                                                                                    |

---

## 1. 决策一：以统一数据格式为枢纽，而不是以模型或硬件为枢纽

### 1.1 决策陈述

把 `LeRobotDataset` 做成整个项目的**中枢契约**：训练、录制、回放、可视化、Hub
分发、流式训练都围绕同一种格式；格式本身的演进（v2.1 → v3.0）被视为一等公民的架构事件，而不是某个模块的内部实现。

### 1.2 证据

| 证据                                                                                       | 内容                                                                                                                           |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `README.md`                                                                                | *"To solve the data fragmentation problem in robotics, we utilize the LeRobotDataset format."*                                 |
| `docs/source/lerobot-dataset-v3.mdx`                                                       | v3 三支柱：Parquet 表格数据、MP4 视觉数据、JSON/Parquet 关系化元数据；核心原则是 **"decoupling storage from the user API"**    |
| 提交 `f55c6e89f` / PR #1412（2025-06-30 创建，2025-09-15 合并）                            | *"Move from episodic file system to files containing chunked episodes"*；目标明确写到支持 DROID 这类大规模数据集               |
| `docs/source/porting_datasets_v3.mdx`                                                      | DROID 1.0.1：1.7 TB（RLDS）/ 8.7 TB（原始），2048 个 TFRecord shard，76,000+ 条轨迹                                            |
| `docs/source/lerobot-dataset-v3.mdx`                                                       | *"To scale to millions of episodes, tabular rows and video frames from multiple episodes are concatenated into larger files."* |
| PR #1412 benchmark                                                                         | 对比 v2.1 与 v3 的 10/50/100/250/500/1000 MB 视频文件切分，指标为下载时间、元数据初始化时间、样本访问速率、内存                |
| `src/lerobot/datasets/storage.py`                                                          | 在 v3 之上再加一层 reader 注册表，LanceDB 作为可选后端（PR #4541, 2026-09-01）                                                 |
| `src/lerobot/datasets/streaming_dataset.py` + `docs/source/training_dataset_streaming.mdx` | 不下载完整数据集即可训练；按 rank/worker 分片，字节预算、MP4 sidecar 索引                                                      |

### 1.3 约束

- **数据碎片化**：不同实验室/机器人用不同格式（RLDS、HDF5、自定义目录），无法直接混合训练。
- **规模跃迁**：v2.1 每 episode 一个 Parquet + 一个 MP4，百万级 episode
  会产生百万级小文件，初始化、inode、对象存储请求数都不可接受。
- **分发后端是 Hub**：必须能在 HF Hub 上按需读取、流式消费，而不是先整包下载。
- **兼容既有生态**：已有成千上万个 `lerobot/*` 数据集和大量社区工具。
- **团队规模**：核心维护者有限，不能为每种数据源维护一套 reader。

### 1.4 备选

| 备选                             | 优点                                                                              | 为什么没选                                                                            |
|----------------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 继续 v2.1（每 episode 一文件）   | 零迁移成本、目录即索引、调试直观                                                  | 文件数随 episode 线性增长；大规模初始化慢；无法高效流式；DROID 这种量级直接不可用     |
| 采用 RLDS / TFRecord 作为主格式  | 与 Open X-Embodiment 生态一致，数据多                                             | 与 PyTorch 训练栈、Hub 预览、MP4 可视化不匹配；视频检索与随机访问弱；仍受 TF 依赖牵制 |
| 每机器人自定义 schema            | 灵活，录制端简单                                                                  | 无法共享、无法统一训练、Hub 上无法比较                                                |
| 直接用 LanceDB 作为唯一格式      | 对象存储随机访问、列式索引强                                                      | 引入较重的后端依赖；生态与可视化工具需重建；团队选择把它作为**可选 reader** 而非默认  |
| v3 文件式 + 关系化元数据（选中） | 文件数与 episode 数解耦；Parquet 内存映射；元数据可查询；MP4 可按字节区间流式读取 | 见"代价"                                                                              |

### 1.5 为什么这样选

1. **服务"共享"目标**：统一格式才能让 Hub 上的数据集被任意策略直接消费；格式即 API。
2. **规模是硬约束**：v3 把"episode 边界"从**文件名**迁移到**元数据**，文件数从 O(episodes) 降到 O
   (shards)，这是百万 episode 的前提。
3. **存储与 API 解耦**：用户仍然按 episode 访问（`dataset.meta.episodes[...]`），但底层是大文件 +
   偏移量。这个分层让后续加入 LanceDB reader、流式 reader 成为可能，而不改用户 API。
4. **可迁移**：提供 `convert_dataset_v21_to_v30.py` 与 DROID 的 SLURM 移植脚本，承认破坏性但给出路径。
5. **可验证**：PR #1412 自带 benchmark，不是"拍脑袋换格式"。

### 1.6 干系人冲突

| 干系人              | 诉求                            | 决策如何影响他们            | 补偿/缓解                                                  |
|---------------------|---------------------------------|-----------------------------|------------------------------------------------------------|
| 已有数据集作者      | 不想重传/重转                   | 必须迁移                    | 提供转换脚本；官方数据集统一转换                           |
| 小规模用户/教学     | 目录直观、调试简单              | v3 元数据间接，定位问题更难 | 保留 episode 级 API、可视化工具、`meta.episodes` DataFrame |
| 大数据团队（DROID） | 能承载 TB 级数据、可 SLURM 并行 | v3 直接受益                 | `examples/port_datasets/` 提供端到端脚本                   |
| 社区工具作者        | API 稳定                        | 路径/元数据变化导致工具失效 | 路径模板写入 `info.json`，尽量集中契约                     |
| 维护者              | 降低长期 IO 支持成本            | 短期迁移工作量大            | benchmark + 官方数据集先迁移，形成示范                     |

【推断】最大的冲突是"**小规模用户的直观性** vs **大规模用户的可行性**"。LeRobot
选择优先满足后者，因为它把"共享大数据"视为项目存在的理由；对前者的补偿是保留 episode 级 API 和可视化工具。

### 1.7 代价

- **破坏性变更**：v2.1 数据集不能直接读；必须转换。`docs/source/backwardcomp.mdx` 记录了多轮此类迁移。
- **元数据复杂度上升**：episode 视图靠 `dataset_from_index` / `dataset_to_index`
  重建，出错时定位比"一个文件就是一个 episode"困难。
- **工具链全面翻新**：可视化、replay、编辑、统计、聚合都要跟着改（PR #1412 同时改了 `aggregate.py`、
  `video_utils.py`、sampler、测试夹具等）。
- **存储布局成为长期包袱**：一旦外界按 v3 路径模板写工具，后续格式变更的协调成本极高。
- **写入路径更复杂**：录制时要维护跨 episode 的文件切分、row group、视频编码顺序；PR #3807 专门修"一个
  episode 一个 row group"的约束，说明这类细节容易出错。

### 1.8 反事实推演

如果当年选择"继续 v2.1 + 只做流式读取"：

- 小数据集体验不变，迁移成本为零；
- 但 DROID 级数据仍需先下载/展开成百万小文件，Hub 上的对象存储请求成本、训练初始化时间都不可接受；
- 最终会出现"两套格式"（小数据 v2.1、大数据自定义），共享目标被破坏。

【推断】因此 v3 不是"更优雅"，而是"不这样做就无法兑现共享承诺"。

---

## 2. 决策二：硬件抽象按"能力"而非"外形"划分，核心精选、长尾插件化

### 2.1 决策陈述

用 `Robot` / `Teleoperator` 两个独立抽象替代按外形分类的 `ManipulatorRobot` / `MobileManipulator`
；核心仓库只原生维护一组高价值硬件，其余通过第三方插件包扩展。

### 2.2 证据

| 证据                                 | 内容                                                                                                                                                                                                |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PR #777（2025-06-05 合并）           | *"Current robot abstractions are based on form factor... hard to read, maintain and scale"*；*"the concept of the robot and its teleoperating control device are mixed together in the same class"* |
| PR #777 动机                         | 用户在新手营/黑客松中大量时间花在配置电机与校准；中间件问题导致通信不可靠；旧测试依赖真实硬件，慢且脆                                                                                               |
| `src/lerobot/robots/robot.py`        | 抽象基类只要求 `observation_features` / `action_features` / `is_connected` / `connect` / `disconnect` / `get_observation` / `send_action` / `calibrate`；`config_class` + `name` 两个类属性         |
| `docs/source/backwardcomp.mdx`       | PR #777 明确标注 *"not backward-compatible"*：关节范围从 `-180..180°` 改为 `-100..100`，零点改为行程中点                                                                                            |
| `CONTRIBUTING.md`                    | *"Adding new hardware? Robots, teleoperators, and cameras usually work best as a standalone plugin package rather than a change to the core library."*                                              |
| `docs/source/third_party_robots.mdx` | 第三方硬件通过 `lerobot_robot_*` / `lerobot_teleoperator_*` 包名自动发现；文档用 ⚠️ 标注 fork/扩展                                                                                                  |
| `src/lerobot/utils/import_utils.py`  | `register_third_party_plugins()` 用 `importlib.metadata.distributions()` 扫描六类前缀                                                                                                               |
| 当前代码                             | 主库仍有 15 个 robot、15 个 teleoperator 目录（SO-101、Koch、LeKiwi、OpenArm、Unitree G1、YAM 等）                                                                                                  |

### 2.3 约束

- **用户结构**：大量用户是从 SO-100/SO-101 这类低成本机械臂入门；开箱即用是留存关键。
- **硬件长尾**：工业臂、灵巧手、VR 遥操作、移动底盘层出不穷，主库不可能全覆盖。
- **维护成本**：每个原生驱动都带来 SDK、校准逻辑、CI、文档、固件兼容的长期负担。
- **测试环境**：CI 没有真实硬件，旧实现"检测到硬件就连接"导致测试又慢又脆（PR #777 明确提到）。
- **实时控制**：不同硬件的能力差异（位置保持、命令保持、速度/力矩控制）无法用一个"外形"概括。

### 2.4 备选

| 备选                               | 优点                                 | 为什么没选                                                     |
|------------------------------------|--------------------------------------|----------------------------------------------------------------|
| 保留外形分类                       | 概念直观，代码复用方便               | 分类边界模糊（轮式双臂算什么？）；遥控器与机器人耦合；难以测试 |
| 只提供纯接口，不提供任何驱动       | 最干净、维护为零                     | 新用户第一步就卡住，违背"降低门槛"                             |
| 所有硬件都进主库                   | 发现性好、版本一致                   | 维护与 CI 爆炸；厂商 SDK 版本冲突；社区 PR 质量不可控          |
| 能力抽象 + 核心精选 + 插件（选中） | 抽象稳定；核心保证体验；长尾交给生态 | 见"代价"                                                       |

### 2.5 为什么这样选

1. **抽象稳定**：`Robot` 只承诺"读观测、发动作、连接/断开、校准"，不假设自由度、底盘、末端执行器，因此能同时容纳
   SO-101、人形 G1、移动底座。
2. **遥操作解耦**：`Teleoperator` 独立后，主从臂、手柄、键盘、手机、VR 可以自由组合，控制策略不必和硬件绑定。
3. **可测试性**：抽象层可以在无硬件时用 mock 测试，PR #777 把"测试可规模化"列为动机之一。
4. **生态杠杆**
   ：插件机制让社区硬件不进入主库也能享受录制/训练/可视化工具链，主库只维护"大家都需要"的那部分。

### 2.6 干系人冲突

| 干系人          | 诉求                       | 决策如何影响他们           | 补偿/缓解                                                         |
|-----------------|----------------------------|----------------------------|-------------------------------------------------------------------|
| SO-100/101 新手 | 插上就能用                 | 核心保留原生驱动，体验最好 | 文档/教程优先覆盖 SO-101                                          |
| 硬件厂商        | 希望官方支持、进入主库     | 只能在插件页曝光           | 提供插件模板、第三方列表；质量高的可后续 in-tree（如 reBot B601） |
| 高级用户        | 自由组合机器人/遥操作/相机 | 抽象解耦后更自由           | `Robot` / `Teleoperator` / `Camera` 独立配置                      |
| 维护者          | 控制 CI 与维护面           | 核心只保留精选硬件         | `CONTRIBUTING.md` 明确引导插件                                    |
| 旧代码用户      | 不想改校准/回放            | 必须迁移                   | `examples/backward_compatibility/replay.py` + 文档                |

【推断】这里的冲突是"**厂商曝光度** vs **核心可控性**"。LeRobot 用"插件页 +
自动发现"给厂商曝光，同时把维护责任留在厂商侧；这是一种典型的两边下注。

### 2.7 代价

- **校准语义破坏**：归一化范围与零点变化导致旧数据集/旧策略回放错误，必须按
  `examples/backward_compatibility/replay.py` 做转换。
- **用户学习成本**：需要理解"主库驱动 vs 插件驱动"、extras、`type` 注册名。
- **生态质量参差**：第三方插件可用性、维护状态不由核心团队保证（文档中用 ⚠️ 标注 fork/扩展）。
- **抽象泄漏**：`supports_position_hold`、`supports_command_hold`
  这类能力位说明"统一接口"最终仍要为实时控制妥协，加入可选能力声明。
- **双轨边界**：什么硬件值得 in-tree 没有硬标准，容易出现"为什么 X 官方支持、Y 不支持"的社区摩擦。

### 2.8 反事实推演

如果保留 `ManipulatorRobot` / `MobileManipulator`：

- 短期内代码复用更直接；
- 但每来一种新形态（人形、轮式双臂、四足+臂）都要改基类或加子类，分类问题无解；
- 测试仍依赖真实硬件，CI 无法规模化；
- 遥操作与机器人仍耦合，手机/VR/手柄等新控制方式难以插入。

【推断】PR #777 的真正动机不是"重构好看"，而是"**让测试和扩展可持续**"。

---

## 3. 决策三：策略采用"核心自研 + 社区插件"双轨，而不是纯框架或全量收编

### 3.1 决策陈述

主库用**纯 PyTorch** 自研并维护一批代表性策略（IL / RL / VLA / World Model / Reward Model），同时允许第三方以
`lerobot_policy_<name>` 包的形式注册新策略，不必 fork 主库。

### 3.2 证据

| 证据                                      | 内容                                                                                                                                                                                                                        |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `README.md`                               | *"LeRobot implements state-of-the-art policies in pure PyTorch"*；表格列出 ACT、Diffusion、VQ-BeT、Pi0、Pi0.5、GR00T、SmolVLA、HIL-SERL、TDMPC 等                                                                           |
| PR #2308（2025-12-03 合并）               | *"It will promote sharing policies without having to fork LeRobot and become incompatible with the ecosystem in a few weeks. It is also easier to maintain policies externally instead of cluttering the default policies"* |
| `docs/source/bring_your_own_policies.mdx` | 明确两条路径：**Plugin (out-of-tree)** 与 **In-tree**；并建议 *"The plugin route is usually the right starting point"*                                                                                                      |
| `src/lerobot/policies/factory.py`         | 约定式解析：`configuration_*` → `modeling_*`，按 `<Name>Policy` 命名；模块在调用时才 import，保持重依赖懒加载                                                                                                               |
| `src/lerobot/configs/policies.py`         | `PreTrainedConfig(draccus.ChoiceRegistry, HubMixin, abc.ABC)`；`@register_subclass("name")` 即 CLI 的 `--policy.type`                                                                                                       |
| 当前代码                                  | `src/lerobot/policies/` 下 32 个策略目录；31 个 `@PreTrainedConfig.register_subclass`；`pyproject.toml` 中 86 个 extras                                                                                                     |

### 3.3 约束

- **SOTA 迭代速度**：VLA/世界模型几乎每月出新，主库不可能全部第一时间吸收。
- **依赖异质性**：不同策略依赖不同版本的 `transformers`、`diffusers`、`sentencepiece`、自定义
  kernel，强行同栈会 resolver 冲突。
- **复现与共享**：论文作者希望"一个包 + 一个 Hub checkpoint"就能被复现。
- **维护人力**：核心团队有限，不能让主库变成策略收容所。
- **商业/研究边界**：部分策略的上游实现有许可证、权重访问或自定义 CUDA kernel 限制，不能直接
  vendoring。

### 3.4 备选

| 备选                                                    | 优点                 | 为什么没选                                         |
|---------------------------------------------------------|----------------------|----------------------------------------------------|
| 只做训练/评估框架，策略全部外置                         | 核心最轻，迭代最快   | 失去"开箱即用"的 SOTA 体验，Hub 上缺少官方基线     |
| 所有策略都进主库                                        | 发现性最好，版本一致 | 依赖冲突、CI 时间、维护负担不可控                  |
| 每个策略一个独立发行包                                  | 隔离彻底             | 版本协同、文档、数据契约同步成本高；用户要装很多包 |
| 双轨：稳定策略 in-tree，实验/第三方 out-of-tree（选中） | 兼顾体验与扩展       | 见"代价"                                           |

### 3.5 为什么这样选

1. **"可共享"需要官方基线**：ACT、Diffusion、Pi0、SmolVLA 等在主库内，保证
   `lerobot-train --policy.type=...` 可用，Hub 上也有官方 checkpoint。
2. **"可贡献"需要低门槛**：插件只需实现 config + policy + processor 工厂三个构件，注册名与
   `--policy.type` 对齐。
3. **依赖隔离**：插件自带依赖，主库不必为每个策略扩大 base install；这与决策四相互支撑。
4. **约定优于配置**：`configuration_*` / `modeling_*` / `<Name>Policy` 的命名约定让工厂无需中心化映射表，新增策略零改核心代码。
5. **论文复现友好**：作者可以发布 `lerobot_policy_xxx` + Hub checkpoint，用户一条命令复现。

### 3.6 干系人冲突

| 干系人   | 诉求               | 决策如何影响他们          | 补偿/缓解                     |
|----------|--------------------|---------------------------|-------------------------------|
| 论文作者 | 快速发布、被复现   | 插件路线最快              | 提供模板与文档；不强制 PR     |
| 普通用户 | 开箱即用、官方保证 | 常用策略 in-tree          | README 表格 + 官方 checkpoint |
| 维护者   | 控制依赖与 CI      | 实验性策略外置            | `all` extra 仍可一键装全量    |
| 企业用户 | 稳定 API、长期支持 | 插件可自行锁版本          | 语义化版本 + 迁移脚本         |
| 硬件厂商 | 策略与自家硬件绑定 | 插件可同时注册策略/机器人 | 插件组合                      |

【推断】双轨的关键不是"哪些进主库"，而是"**进主库的承诺是什么**
"：进主库意味着官方测试、文档、checkpoint；插件则只承诺接口兼容。这种"承诺分层"是维护者与生态之间的隐性契约。

### 3.7 代价

- **双轨的边界感模糊**：什么值得进主库没有硬标准，容易产生"这个策略为什么不官方支持"的社区摩擦。
- **主库仍然很重**：32 个策略目录 + 86 个 extras，CI 需要分层（base/dataset/hardware/viz/gpu）才能跑完。
- **插件兼容性**：插件作者要跟随 `PreTrainedConfig` / `ProcessorStep` 接口变化；主库破坏性变更会外溢到生态。
- **安全边界**：`trust_remote_code` 允许加载 checkpoint 自带的自定义 processor，文档要求调用方显式同意（PR
  #5384），但本质上仍是执行第三方代码。
- **质量参差**：第三方插件的测试、维护、文档不由核心保证；用户踩坑后可能归咎于 LeRobot。

### 3.8 反事实推演

如果只做纯框架：

- 主库会非常轻，CI 快；
- 但用户第一次训练就要自己找策略实现、自己接数据格式、自己处理 Hub artifacts；
- 官方无法提供"ACT/Pi0/SmolVLA 一条命令跑通"的体验，社区会分裂成多个 fork。

如果全量收编：

- 开箱即用最好；
- 但 86 个 extras 会变成 200+，resolver 冲突和 CI 时间不可控；
- 核心团队会被策略维护淹没，硬件与数据格式的长期工作被挤占。

【推断】双轨是唯一能同时满足"官方基线"与"生态速度"的方案，代价是边界治理成本。

---

## 4. 决策四：以"轻量基础安装 + 功能域 extras"作为非功能目标

### 4.1 决策陈述

把 `pip install lerobot` 的默认依赖压到最小（约 15 个核心依赖），其余能力按功能域拆成 extras；用 Facade
`__init__.py` + `require_package()` 守卫，让"缺依赖"变成可操作的错误，而不是 import 崩溃。

### 4.2 证据

| 证据                                | 内容                                                                                                                                                                             |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PR #3362（2026-04-12 合并）         | *"The base `pip install lerobot` currently pulls in ~25+ heavy dependencies ... even though most users only need a subset."*；**base deps 减少约 40%（~25 → ~15）**              |
| PR #3362                            | 新增 feature-scoped extras：`dataset`、`training`、`hardware`、`viz`；组合 extras：`core_scripts`、`evaluation`、`dataset_viz`；CI 分 4 个依赖层                                 |
| PR #3362                            | 明确 trade-off：`gymnasium` 因 envs/policies/robots 深度耦合仍留在 base，留有 TODO；`cmake`/`setuptools` 因 opencv 构建需要保留                                                  |
| `docs/source/installation.mdx`      | *"The base `lerobot` install is intentionally **lightweight**"*；列出 base 仅含 PyTorch、torchvision、numpy、opencv、einops、draccus、huggingface-hub、gymnasium、safetensors 等 |
| `pyproject.toml`                    | 当前 86 个 optional-dependencies 条目；`core_scripts = ["lerobot[dataset]", "lerobot[hardware]", "lerobot[viz]"]`                                                                |
| `src/lerobot/utils/import_utils.py` | `require_package(pkg_name, extra, import_name)` 与 `_foo_available` 标志；插件前缀发现也在此                                                                                     |
| `AGENTS.md` / `CONTRIBUTING.md`     | 测试按 `-m base` / `dataset` / `hardware` / `viz` / `gpu` 分层，未标记的测试只在 base 层运行                                                                                     |
| PR #3023（2026-03-06 合并）         | 最低 Python 从 3.10 提到 3.12；理由包括 3.10 于 2026-10 结束支持、与现代依赖对齐；标注 breaking                                                                                  |

### 4.3 约束

- **用户场景差异大**：只训练、只采数据、只看数据集、只部署，四类用户需要的依赖几乎不相交。
- **依赖解析冲突**：`torch` / `torchcodec` / `transformers` / `diffusers` 的版本窗口互相牵制，fat
  install 更容易 resolver 失败。
- **CI 成本**：全量依赖的测试矩阵时间和机器成本高。
- **首次体验**：`pip install lerobot` 必须成功且不太慢，否则新用户流失。
- **平台差异**：TorchCodec 在 macOS Intel、Linux armv7l 无 wheel，要回退 PyAV；CUDA 驱动版本也影响
  torch 选择。

### 4.4 备选

| 备选                                                     | 优点                 | 为什么没选                                     |
|----------------------------------------------------------|----------------------|------------------------------------------------|
| 单一 fat install                                         | 用户零思考，文档简单 | 体积大、冲突多、CI 慢；与"低门槛"目标冲突      |
| 拆成多个独立发行包（`lerobot-core`、`lerobot-dataset`…） | 隔离最彻底           | 版本协同、命名空间、迁移成本高；生态尚未准备好 |
| 每个功能一个 conda 环境                                  | 隔离干净             | 用户负担重，跨环境调试困难                     |
| 单包 + feature extras + facade + 守卫（选中）            | 一个发行名、按需安装 | 见"代价"                                       |

### 4.5 为什么这样选

1. **默认成功**：`pip install lerobot` 在普通笔记本上快速成功，先让用户跑起来。
2. **按工作流而非按库组织**：`core_scripts`（录制/回放/校准/遥操作）、`training`、`evaluation` 直接映射到
   CLI 入口，用户不需要理解底层依赖图。
3. **保留演进空间**：extras 是 `pyproject.toml` 内部的组合，不需要新仓库/新包名即可调整边界。
4. **CI 可分层**：base/dataset/hardware/viz 四层让每个 PR 的快速测试可控，完整测试放到审批后的 full
   流程。
5. **与插件架构互补**：插件自带依赖，主库只保留接口；这使"策略爆炸"不会直接变成"安装爆炸"。

### 4.6 干系人冲突

| 干系人                         | 诉求         | 决策如何影响他们                       | 补偿/缓解                                             |
|--------------------------------|--------------|----------------------------------------|-------------------------------------------------------|
| 新手                           | 一条命令装完 | 需要选 extras                          | README 给常见组合；`core_scripts`/`training` 直接映射 |
| 高级用户/研究者                | 全量、可复现 | `uv sync --extra all` / `lerobot[all]` | 保留 `all` extra                                      |
| CI 维护者                      | 测试快、稳定 | 分层测试                               | `-m base/dataset/hardware/viz/gpu`                    |
| 依赖上游（torch/transformers） | 版本窗口     | extras 让不同策略用不同版本            | 每策略独立 extra                                      |
| 文档作者                       | 说明简单     | extras 组合多，文档变长                | 安装页给映射表                                        |

【推断】这里的核心冲突是"**首次体验的简单性** vs **长期依赖的可维护性**"。LeRobot
选择把简单性放在"默认路径"（base + 一两个常用 extra），把复杂性留给"长尾路径"（86 个 extras + 插件）。

### 4.7 代价

- **extras 组合爆炸**：86 个条目，用户很难判断"我到底要装哪几个"；文档必须维护一张映射表。
- **代码被 import 守卫污染**：`TYPE_CHECKING or _foo_available` 模式遍布模块顶部，可读性和静态检查复杂度上升。
- **部分耦合无法拆干净**：`gymnasium` 仍留在 base，`pyproject.toml` 中留有 TODO，说明 envs 与 core
  的耦合是已知技术债。
- **错误体验后移**：缺包从"安装时报错"变成"运行时 `require_package` 报错"，虽然有指引，但发现时机更晚。
- **Python 3.12+ 本身也是取舍**：放弃 3.10/3.11 用户，换取现代语法与依赖生态对齐。
- **平台矩阵**：TorchCodec/PyAV、CUDA/CPU、macOS/Linux/Windows 的组合使 extras 不是纯粹的功能划分，还带平台标记。

### 4.8 反事实推演

如果保持 fat install：

- 用户无需思考 extras；
- 但 `torch` + `transformers` + `diffusers` + 硬件 SDK 的 resolver 冲突会让相当一部分用户装不上；
- CI 只能跑全量，PR 反馈时间变长；
- 插件策略的依赖会不断抬高 base，最终不可维护。

【推断】extras 不是"打包洁癖"，而是**让 32 个策略和 15 种硬件能共存于一个发行包**的必要条件。

---

## 5. 决策五：实时性目标是"控制不因推理停顿"，而非硬实时

### 5.1 决策陈述

承认大模型 chunk 推理慢于机器人执行，明确**不承诺硬实时**；通过本地 RTC、远程 policy
server、动作缓冲与拼接，把目标定义为"局部控制不中断、等待有界、动作可预测"，并在运动前做策略/机器人/协议兼容性准入检查。

### 5.2 证据

| 证据                                     | 内容                                                                                                                                       |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `docs/source/rtc.mdx`                    | 大策略一次生成约 50 步 chunk；RTC 异步生成下一 chunk，并用 guidance 让新 chunk 与已执行前缀对齐                                            |
| `docs/source/remote_inference.mdx`       | *"the robot keeps executing the actions it already has while the server computes the next ones, so motion no longer pauses for inference"* |
| `src/lerobot/remote_inference/README.md` | *"It is not a hard-real-time controller: camera, actuator and local processing calls can still delay a control tick."*                     |
| 同上                                     | 非目标明确列出：并发模型共享、batch serving、自动重连、history-aware policy、公共多租户托管均**不在**当前实现内                            |
| PR #4937（2026-10-13 合并）              | 新增 `lerobot-policy-server` 与 `lerobot-rollout --inference.type=remote`，Zenoh 传输；替换旧的 `async_inference`                          |
| `docs/source/rtc.mdx`                    | `execution_horizon` 典型值 8–12 步；guided（通用 flow-matching）与 trained（需 Pi05 专门训练）两种模式                                     |
| `docs/source/hardware_guide.mdx`         | 轻量 BC 2–6 GB VRAM，大 VLA 24–40 GB；训练通常 5–10 epochs                                                                                 |
| `src/lerobot/inference/`                 | `sync.py`、`rtc.py`、`dispatch.py`、`latency.py`、`chunk_settings.py` 等，说明这是可替换的引擎层                                           |

### 5.3 约束

- **物理约束**：30 FPS 控制环意味着每 33 ms 要有动作；大 VLA 一次推理可能几百毫秒到数秒。
- **硬件分布**：机器人旁边常常只有笔记本/树莓派，GPU 在另一台机器。
- **安全约束**：网络延迟、丢包、服务端故障都不能让机器人乱动；等待期间必须有"保持"语义。
- **工程约束**：Python GIL、相机/电机 SDK 阻塞、序列化开销都使"硬实时"不现实。
- **策略差异**：并非所有策略都支持 RTC/远程（ACT 需关闭 temporal ensembling；history-dependent
  策略需额外集成）。

### 5.4 备选

| 备选                                           | 优点                     | 为什么没选                                           |
|------------------------------------------------|--------------------------|------------------------------------------------------|
| 同步推理（算完再动）                           | 实现最简单、行为最可预测 | 每个 chunk 边界停顿；大模型下动作不连续              |
| 只做本地 RTC                                   | 无网络、延迟低           | 仍需本机 GPU；小设备跑不动大模型                     |
| 只做远程 server                                | GPU 可分离               | 无本地兜底；网络抖动直接体现为动作空缺               |
| ROS 2 / RTOS 实时控制栈                        | 强实时保证、生态成熟     | 工程量大、Python 生态割裂、与"Python-native"定位冲突 |
| sync + local RTC + remote 三种后端并存（选中） | 按场景选择；渐进增强     | 见"代价"                                             |

### 5.5 为什么这样选

1. **承认现实**：与其承诺做不到的硬实时，不如把"停顿"变成可调参数（`refill_seconds`、`chunk_merge`
   、blending、`execution_horizon`）。
2. **三种后端覆盖三种部署**：`sync` 用于小模型/调试，`rtc` 用于本机 GPU，`remote` 用于 GPU 分离。
3. **安全前置**：admission 在运动前校验 feature 名称、形状、语义、单位、模式；不支持的机器人/策略直接拒绝，而不是运行中才发现。
4. **有界等待**：动作短缺时使用 position hold / command
   hold，超时按配置停机；把"未知"变成"可控的降级"。
5. **与部署策略解耦**：`rollout/strategies`（base/sentry/highlight/episodic/dagger）负责"怎么跑"，
   `inference/` 负责"怎么算"，二者可以独立演进。

### 5.6 干系人冲突

| 干系人          | 诉求                         | 决策如何影响他们               | 补偿/缓解                               |
|-----------------|------------------------------|--------------------------------|-----------------------------------------|
| 研究者          | 跑最大的 VLA、不想被延迟限制 | 远程模式把 GPU 分离            | 提供 `remote` + RTC + 可调 refill       |
| 硬件/安全工程师 | 不能乱动、要有停机语义       | 明确非硬实时；admission + hold | `supports_position_hold` 声明、超时停机 |
| 资源受限用户    | 不想买 GPU                   | 可用远程 server                | 两进程部署                              |
| 维护者          | 不要在核心引入实时系统       | Python 原生实现 + 可选服务     | 把实时性责任交给部署方                  |
| 策略作者        | 不想为每个策略实现异步       | 共享 `inference` 引擎          | RTC 对 flow-matching 策略通用           |

【推断】最大的冲突是"**性能上限** vs **安全可解释性**"。LeRobot
选择把"不保证实时"写在设计文档里，把"可控降级"做成显式契约；这比含糊承诺"实时"更诚实，也更容易在出问题时界定责任。

### 5.7 代价

- **部署复杂度**：远程模式需要两个进程、Zenoh 配置、网络/防火墙、服务端预热与单客户端会话管理。
- **驱动能力成为契约**：机器人必须声明 `supports_position_hold` / `supports_command_hold`
  ，否则远程模式不可用；这把硬件差异泄漏到了推理层。
- **策略支持矩阵**：并非所有策略都支持 RTC/远程（ACT 需关闭 temporal ensembling；history-dependent
  策略需额外集成）。
- **不能多租户**：一个 server 一个模型、一个活跃客户端；资源利用率低，扩展要靠部署多个实例。
- **调试难度**：异步 + 网络 + 拼接，出问题时需要区分模型、传输、执行三段。
- **配置面变大**：`refill_seconds`、`chunk_merge`、blending、`execution_horizon`、`max_payload_bytes`
  等参数需要调优。

### 5.8 反事实推演

如果坚持同步推理：

- 实现简单，行为可预测；
- 但 Pi0/Pi0.5 这类大模型在每个 chunk 边界停顿数百毫秒，机器人动作会明显一顿一顿；
- 用户会自己在外面写线程/队列，形成碎片化实现；
- 远程 GPU 场景无法支持。

如果直接上 ROS 2：

- 实时性与生态更好；
- 但 LeRobot 的 Python-native、pip 安装、跨平台定位会被破坏；
- 与 Hugging Face 的 Python 生态整合成本高。

【推断】三种后端并存是"渐进增强"：不强迫所有人用异步，但给需要的人一条官方路径。

---

## 6. 汇总对照

| # | 决策                               | 主要非功能目标                                  | 关键代价                           | 最难回退的部分                             |
|---|------------------------------------|-------------------------------------------------|------------------------------------|--------------------------------------------|
| 1 | 统一数据集格式，v3 文件式          | 规模（百万 episode）、初始化/访问性能、Hub 流式 | 破坏性迁移、元数据复杂、工具链翻新 | 外部工具按 v3 路径/元数据写死              |
| 2 | 能力型硬件抽象 + 核心精选/长尾插件 | 可维护性、可测试性、生态扩展                    | 校准语义破坏、插件质量参差         | 社区已按 `Robot`/`Teleoperator` 契约开发   |
| 3 | 策略双轨（in-tree + 插件）         | 开箱即用、生态贡献、依赖隔离                    | 维护面大、插件兼容、远程代码安全   | 32 个 in-tree 策略与 86 个 extras 的依赖图 |
| 4 | 轻量 base + feature extras         | 安装成功率/体积、CI 成本、依赖隔离              | extras 复杂、import 守卫、耦合残留 | 用户安装习惯与 CLI→extras 映射             |
| 5 | 非硬实时的异步推理                 | 动作连续性、等待有界、安全准入                  | 部署复杂、驱动能力契约、支持矩阵   | Zenoh 协议、动作拼接语义、hold 契约        |

### 6.1 决策之间的依赖关系

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart LR
    D1["D1 统一数据格式"] --> D3["D3 策略双轨"]
    D1 --> D5["D5 异步推理"]
    D2["D2 硬件能力抽象"] --> D5
    D3 --> D4["D4 轻量安装"]
    D2 --> D4
    D3 --> D5
    D4 -.->|" 插件自带依赖 "| D2
    D5 -.->|" 远程 server 独立镜像 "| D4
```

【推断】这不是五条独立决策，而是一组**互相强化的取舍**：

- 没有 D1 的统一数据契约，D3 的 32 个策略就无法共享同一套训练/评估数据流；
- 没有 D2 的能力抽象，D5 的 remote/RTC 就无法声明 hold 语义；
- 没有 D4 的 extras 隔离，D3 的策略爆炸会直接压垮安装；
- D4 的插件机制又反过来支撑 D2/D3 的长尾。

### 6.2 决策的"可逆性"排序

从最容易回退到最难回退：

1. **D4（extras 划分）**：改 `pyproject.toml` + 文档即可，用户安装命令会变，但代码契约不变。
2. **D5（异步推理）**：可以回退到 `sync`，但要放弃远程/GPU 分离能力；协议与 hold 契约会保留。
3. **D2（硬件抽象）**：可以加回兼容层，但社区插件已按新契约开发，回退会破坏生态。
4. **D3（策略双轨）**：可以全量收编或全量外置，但会引发依赖/维护地震。
5. **D1（数据格式）**：最难回退；外部工具、Hub 数据集、训练脚本都已按 v3 写死。

【推断】这个排序也解释了为什么 D1 被选为第一份 ADR：它是整个项目最深的"地基层"。

---

## 7. 证据强度与局限

| 证据类型          | 强度                 | 说明                                                                  |
|-------------------|----------------------|-----------------------------------------------------------------------|
| PR 描述与提交历史 | 强                   | 直接记录动机、权衡、breaking 标注                                     |
| 官方文档          | 强                   | `docs/source/*.mdx` 随代码发布，描述"设计意图"                        |
| 代码结构          | 强                   | 注册表、工厂、目录布局是可验证事实                                    |
| Release notes     | 中                   | 主要是变更列表，动机较少                                              |
| Issue 讨论        | 中（本次未大量引用） | 受网络访问限制，主要通过 PR 描述与文档间接引用；未逐条核对 issue 线程 |
| Benchmark         | 中                   | PR #1412 的 benchmark 是自测，未做第三方复现                          |

**局限**：本报告没有逐一分析 GitHub issue 中的争论线程；"干系人冲突"部分主要依据 PR
描述、CONTRIBUTING、文档中的明示取舍，以及架构约束的合理推断。若需要更强证据，可补充：

- `gh issue list --search "..."` 检索安装/兼容性/性能相关讨论；
- 对关键 PR 的 review comments 做文本分析；
- 对 v2.1 vs v3 做本地复现 benchmark。

---

## 8. 一句话总结

LeRobot 的需求决策有一条一致的价值排序：**先让数据与契约可共享，再让实现可插拔，最后才追求单点性能**
。它愿意为此承受破坏性迁移、依赖拆分和异步复杂度，因为这些成本由维护者与早期用户承担，而收益（统一格式、插件生态、跨硬件复用）由整个社区分享。
