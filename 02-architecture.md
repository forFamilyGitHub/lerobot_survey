# 二、架构还原与关键决策

> 证据基线：本地仓库 HEAD `83a9ac3d8`（2026-12-08），版本 `0.7.1`。
> 模块数量按 `src/lerobot/` 目录统计；PR 号可用 `gh pr view <号>` 复核。
> 下图配色遵循"黑底白字"，仅用黑白灰表达层次。

---

## 0. 阅读地图

本文按"静态结构 → 运行时形态 → 模式判断 → 关键决策 → 数据流 → 质量属性 → 风险"展开：

| 小节 | 回答的问题                              |
|------|-----------------------------------------|
| 1    | 代码被分成哪些模块？边界在哪？          |
| 2    | 运行时有哪些进程/服务？默认形态是什么？ |
| 3    | 它最接近哪种架构模式？证据是什么？      |
| 4    | 哪三条决策影响面最大、最难回退？        |
| 5    | 一次训练/一次部署的数据怎么流动？       |
| 6    | 这些结构选择在质量属性上表现如何？      |
| 7    | 还有哪些结构性风险？                    |

---

## 1. 静态模块划分

### 1.1 总览图

下图按"入口 → 编排 → 领域 → 基础设施"四层还原 `src/lerobot` 的静态结构。分层是**逻辑分层**
，不是严格的依赖倒置：`configs` 会引用 `envs`，`common` 允许引用重模块，`factory` 通过懒 import
打破静态依赖。这是刻意保留的工程折中。

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart TB
    subgraph L1["入口层 Presentation"]
        CLI["lerobot-* CLI<br/>scripts/ 25 个模块 · 23 个入口"]
        PYAPI["Python API<br/>from lerobot.policies import ..."]
    end

    subgraph L2["配置与编排 Orchestration"]
        CFG["configs/<br/>draccus dataclass + ChoiceRegistry"]
        TRAIN["训练/评估编排<br/>TrainPipelineConfig · EvalConfig"]
        ROLL["部署编排<br/>rollout/ · strategies/"]
        REC["数据采集编排<br/>record · teleoperate · replay · calibrate"]
    end

    subgraph L3["领域层 Domain"]
        POL["policies/<br/>32 个目录 · 31 个注册策略"]
        PRO["processor/<br/>ProcessorStep · 两类 Pipeline"]
        DS["datasets/<br/>LeRobotDataset · reader/writer · streaming"]
        HW["robots/ teleoperators/ cameras/ motors/<br/>15 · 15 · 3 · 4 类驱动"]
        ENV["envs/ sim/<br/>Gymnasium 适配 · 11 个仿真集成"]
        INF["inference/ remote_inference/<br/>sync · RTC · remote"]
        RM["rewards/ rl/ annotations/<br/>奖励 · 强化学习 · 标注"]
    end

    subgraph L4["基础设施 Infrastructure"]
        HUB["Hub 与存储<br/>huggingface_hub · fsspec · safetensors"]
        TR["transport/<br/>Envelope · Codec · Zenoh"]
        DIST["optim/ distributed/ jobs/<br/>优化器 · FSDP · HF Jobs"]
        UTIL["utils/ common/ lerobot_types.py<br/>类型 · 常量 · 设备 · 导入守卫"]
    end

    CLI --> CFG
    PYAPI --> POL
    CFG --> TRAIN
    CFG --> ROLL
    CFG --> REC
    TRAIN --> POL
    TRAIN --> DS
    TRAIN --> PRO
    ROLL --> POL
    ROLL --> INF
    ROLL --> HW
    ROLL --> DS
    REC --> HW
    REC --> DS
    POL --> PRO
    POL --> UTIL
    DS --> HUB
    DS --> UTIL
    HW --> UTIL
    ENV --> DS
    INF --> TR
    INF --> POL
    PRO --> UTIL
    RM --> POL
    RM --> DS
    TR --> UTIL
    HUB --> UTIL
    DIST --> UTIL
```

### 1.2 四层职责表

| 层       | 模块                                                                     | 职责                                         | 明确不负责         | 典型入口                                 |
|----------|--------------------------------------------------------------------------|----------------------------------------------|--------------------|------------------------------------------|
| 入口     | `scripts/`                                                               | CLI 解析、装配、信号处理、生命周期           | 算法与设备细节     | `lerobot-train`、`lerobot-rollout`       |
| 编排     | `configs/`、`rollout/`                                                   | 把配置翻译成组件图；决定训练/评估/部署的流程 | 具体算法实现       | `TrainPipelineConfig`、`RolloutStrategy` |
| 领域     | `policies/`、`processor/`、`datasets/`、`robots/`、`envs/`、`inference/` | 领域模型与规则                               | 进程管理、网络传输 | `PreTrainedPolicy`、`LeRobotDataset`     |
| 基础设施 | `utils/`、`transport/`、`optim/`、`distributed/`                         | 技术细节：设备、序列化、优化器、网络         | 业务判断           | `EnvTransition` codec、`AdamWConfig`     |

### 1.3 模块依赖规则（观察到的约定，不是强制的架构测试）

| 规则                   | 表现                                                          | 证据                                                         |
|------------------------|---------------------------------------------------------------|--------------------------------------------------------------|
| 入口只做装配           | `scripts/*.py` 主要是参数解析 + 调用 `rollout`/`train`/`eval` | `src/lerobot/scripts/lerobot_train.py`、`lerobot_rollout.py` |
| 领域模块不反向依赖入口 | `policies/`、`datasets/` 不 import `scripts/`                 | 目录 import 检查                                             |
| 跨模块走 facade        | `from lerobot.datasets import LeRobotDataset` 而不是深层路径  | PR #3362 的 Facade 模式                                      |
| 重依赖懒加载           | `policies/factory.py` 在调用时才 import `modeling_*`          | `get_policy_class` 的 docstring                              |
| 可选依赖有守卫         | `TYPE_CHECKING or _foo_available` + `require_package`         | `utils/import_utils.py`                                      |
| 同模块内相对导入       | `from .config import RobotConfig`                             | `robots/robot.py`                                            |
| 跨模块绝对导入         | `from lerobot.processor import PolicyProcessorPipeline`       | `policies/factory.py`                                        |

### 1.4 扩展点契约表（微内核的"系统调用表"）

| 扩展点      | 配置基类                                | 注册方式                                           | 解析/工厂                                  | CLI 示例                            |
|-------------|-----------------------------------------|----------------------------------------------------|--------------------------------------------|-------------------------------------|
| 策略        | `PreTrainedConfig(ChoiceRegistry)`      | `@PreTrainedConfig.register_subclass("act")`       | `policies/factory.py::get_policy_class`    | `--policy.type=act`                 |
| 机器人      | `RobotConfig(ChoiceRegistry)`           | `@RobotConfig.register_subclass("so101_follower")` | `robots/` 约定 + `config_class`            | `--robot.type=so101_follower`       |
| 遥操作      | `TeleoperatorConfig(ChoiceRegistry)`    | `@TeleoperatorConfig.register_subclass(...)`       | 同上                                       | `--teleop.type=so101_leader`        |
| 相机        | `CameraConfig(ChoiceRegistry)`          | `@CameraConfig.register_subclass(...)`             | `cameras/` 约定                            | `--robot.cameras.front.type=opencv` |
| 环境        | `EnvConfig(ChoiceRegistry)`             | `@EnvConfig.register_subclass("libero")`           | `envs/factory.py`                          | `--env.type=libero`                 |
| 部署策略    | `RolloutStrategyConfig(ChoiceRegistry)` | 子类注册                                           | `rollout/strategies/`                      | `--strategy.type=sentry`            |
| 奖励模型    | `RewardModelConfig(ChoiceRegistry)`     | 子类注册                                           | `rewards/`                                 | 奖励评分流程                        |
| 数据集后端  | 模块字符串注册表                        | `register_dataset_reader("lance", ...)`            | `datasets/storage.py::make_dataset_reader` | 存储格式选择                        |
| 处理器 step | `ProcessorStepRegistry`                 | 注册 step 类                                       | `processor/pipeline.py`                    | pipeline JSON                       |
| 第三方包    | 包名前缀                                | `importlib.metadata` 自动 import                   | `register_third_party_plugins()`           | `pip install lerobot_policy_*`      |

这张表是判断"微内核"的核心证据：**核心提供注册表与解析规则，具体实现是可替换的配置子类**
。新增一种策略/机器人/环境，原则上不需要改核心代码。

---

## 2. 运行时形态

### 2.1 默认：单进程库

绝大多数用法是单进程：

```bash
lerobot-train --policy.type=act --dataset.repo_id=...
lerobot-record  --robot.type=so101_follower --teleop.type=so101_leader
lerobot-rollout --policy.path=... --robot.type=...
```

此时没有网络边界，模块间是进程内函数调用。`envs/` 可以用 `use_async_envs=true` 起 worker 进程，但那是
**并行执行**，不是服务拆分。

### 2.2 可选：客户端—服务器

只有显式选择 `remote` / `env.server` 时才出现进程/网络边界：

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart LR
    subgraph ROBOT["机器人计算机（可无 GPU）"]
        CAM["相机 / 电机 / 遥操作"]
        CTRL["rollout 控制线程"]
        BUF[("动作缓冲区<br/>ChunkRuntime")]
        REC["Recorder<br/>LeRobotDataset v3"]
        CAM <--> CTRL
        CTRL <--> BUF
        CTRL --> REC
    end

    subgraph PS["策略服务器（GPU）"]
        SRV["SessionWorker<br/>单模型 · 单活跃客户端"]
        POL["Policy + 已保存的 Processor"]
        SRV <--> POL
    end

    subgraph ES["环境服务器（仿真，可选 Docker）"]
        ENVS["LocalVectorEnv<br/>sim/integrations/*"]
    end

    HUB[("Hugging Face Hub<br/>数据集 / 模型 / 空间")]
    CTRL <-->|" Zenoh<br/>observation / action chunk "| SRV
    CTRL <-->|" Zenoh<br/>step / observation "| ENVS
    REC -->|" upload "| HUB
    POL -->|" from_pretrained "| HUB
```

### 2.3 部署形态矩阵

| 形态               | 进程数                      | 网络  | 适用场景                  | 证据                        |
|--------------------|-----------------------------|-------|---------------------------|-----------------------------|
| 本地训练           | 1 + DataLoader workers      | 无    | 单机/多卡训练             | `lerobot-train`             |
| 本地同步推理       | 1                           | 无    | 小模型、调试              | `--inference.type=sync`     |
| 本地 RTC           | 1 + 推理线程                | 无    | 本机有 GPU、大 chunk 策略 | `--inference.type=rtc`      |
| 远程推理           | 2（客户端 + policy server） | Zenoh | 机器人无 GPU / GPU 在别处 | `--inference.type=remote`   |
| 仿真评估（本地）   | 1                           | 无    | 快速评估                  | `--env.type=libero`         |
| 仿真评估（服务化） | 2（客户端 + env server）    | Zenoh | 仿真依赖与策略依赖冲突    | `--env.server.endpoint=...` |
| 托管训练           | 1 + HF Jobs                 | HTTPS | 无本地 GPU                | `--job.target=a10g-large`   |

### 2.4 进程内线程模型（远程模式）

| 线程/组件                      | 职责                             | 不负责        |
|--------------------------------|----------------------------------|---------------|
| rollout 控制线程               | 抓观测、发动作、插值、hold       | 等待模型/网络 |
| remote worker                  | 编码、请求/应答、结果验收        | 电机调度      |
| 服务端 protocol pump           | 准入、限流、会话                 | 模型执行      |
| `SessionWorker` 执行线程       | 策略/processor 调用、reset、语言 | 网络          |
| `ChunkRuntime` / `ActionQueue` | 请求/队列/代际的原子切换         | 策略语义      |

`remote_inference/README.md` 明确："The control thread captures observations and asks for the next
action or interpolation step. It never waits for a model or network round trip."
这是"控制面与数据面分离"的直接证据。

---

## 3. 架构模式判断

### 3.1 结论

LeRobot 最接近 **"分层 + 微内核（注册表式插件）的模块化单体"（layered modular monolith with a
microkernel extension model）**，并在部署层面提供**可选的客户端—服务器**边界。

一句话：**核心是配置注册表 + 工厂 +
数据契约；周边是可插拔的策略/硬件/环境；服务化只是可选的运行时包装。**

### 3.2 模式评分卡

| 模式                           | 匹配度 | 判断依据                                                      | 反证                                                             |
|--------------------------------|--------|---------------------------------------------------------------|------------------------------------------------------------------|
| 分层（Layered）                | 高     | 入口/编排/领域/基础设施四层清晰；facade 控制跨层访问          | 不是严格单向依赖：`configs` 引用 `envs`，`common` 允许重依赖     |
| 微内核（Microkernel）          | 高     | `ChoiceRegistry` + 工厂 + 插件发现；核心不含具体策略/硬件实现 | 插件是进程内 Python 类，不是独立进程；没有正式 plugin API 版本号 |
| 事件驱动（Event-driven）       | 中低   | rollout 控制循环、RTC 异步 worker、动作缓冲                   | 没有 broker/事件总线；`EnvTransition` 是值对象不是消息           |
| 微服务（Microservices）        | 低     | 有 `policy_server` / `env_server` 两个可选服务                | 单一发行包、单进程默认、无独立部署/版本/数据库                   |
| 云原生（Cloud-native）         | 低中   | Hub 作为制品库、HF Jobs 托管训练、Docker 镜像                 | 运行时不依赖云控制平面；默认本地                                 |
| 管道-过滤器（Pipes & Filters） | 中高   | `DataProcessorPipeline` 是显式的 step 链                      | 只覆盖数据变换，不覆盖整体架构                                   |
| 六边形/端口-适配器             | 中     | `Robot`/`Teleoperator`/`Camera` 是端口，驱动是适配器          | 没有显式的 domain/application 分层与依赖倒置容器                 |

### 3.3 证据对照（逐项）

| 模式特征          | LeRobot 的表现                                                                            | 证据                                                                                                                                                                                 |
|-------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **分层**          | 入口（CLI）→ 配置/编排 → 领域 → 基础设施；每层有明确职责                                  | `src/lerobot/scripts/`、`configs/`、`policies/`、`utils/`；`AGENTS.md` 的 Architecture 一节                                                                                          |
| **微内核**        | 核心只提供配置注册表、工厂、数据容器、传输协议；具体策略/硬件/环境是"插件"                | `PreTrainedConfig(draccus.ChoiceRegistry)`；`ProcessorStepRegistry`；`RobotConfig(ChoiceRegistry)`；`datasets/storage.py` 的 reader 注册表                                           |
| **插件发现**      | 第三方包按前缀自动 import，无需改核心代码                                                 | `utils/import_utils.py::register_third_party_plugins` 扫描 `lerobot_policy_` / `lerobot_robot_` / `lerobot_camera_` / `lerobot_teleoperator_` / `lerobot_env_` / `lerobot_strategy_` |
| **约定式扩展**    | 工厂不维护中心映射表，按 `configuration_x` → `modeling_x` → `<X>Policy` 解析              | `policies/factory.py::get_policy_class`                                                                                                                                              |
| **管道-过滤器**   | `DataProcessorPipeline` 串联 `ProcessorStep`；`EnvTransition` 是过滤器间的数据            | `processor/pipeline.py`、`processor/converters.py`                                                                                                                                   |
| **端口-适配器**   | `Robot`、`Teleoperator`、`Camera` 是硬件端口；Feetech/Dynamixel/OpenCV/RealSense 是适配器 | `robots/robot.py`、`teleoperators/teleoperator.py`、`cameras/camera.py`                                                                                                              |
| **事件驱动？**    | 局部有：rollout 控制循环、RTC 异步 worker、动作缓冲；但没有事件总线/消息中间件作为主架构  | `rollout/controller.py`、`inference/rtc.py`、`rollout/ring_buffer.py`                                                                                                                |
| **微服务？**      | 否：单包、单进程默认；服务端是可选的部署形态                                              | `pyproject.toml` 单一 `lerobot` 包；`remote_inference/README.md` 的单客户端约束                                                                                                      |
| **云原生？**      | 部分：Hub 作为制品仓库，HF Jobs 作为托管训练；运行时不依赖云                              | `jobs/`、`docs/source/hardware_guide.mdx` 的 HF Jobs 一节                                                                                                                            |
| **数据/控制分离** | 是：录制、训练、推理共享同一数据契约；控制环不与模型加载耦合                              | `datasets/` + `processor/` + `rollout/` 的边界                                                                                                                                       |

### 3.4 为什么不是其他模式

**不是纯分层**：纯分层要求依赖单向、下层不知道上层。LeRobot 的 `configs` 反向引用 `envs`（
`from lerobot import envs`），`common` 允许引用重模块，`factory` 通过懒 import
打破静态依赖。这些是"分层为表、插件为里"的证据。

**不是微服务**：所有模块共享同一进程、同一 Python 解释器、同一份配置；`env_server` / `policy_server`
只是把**已有模块**包了一层传输，不是独立业务服务。PR #4888 明确说 env server 是"own process or Docker
image, no torch"，目的是隔离仿真依赖，而不是业务拆分。

**不是事件驱动**：没有 broker、没有事件溯源；`EnvTransition` 是数据管道里的值对象，不是消息。RTC
的异步是"生产/消费动作 chunk"的并发模式，不是系统级事件架构。

**不是云架构**：Hub 是分发面，不是计算面；训练可在本地、集群或 HF Jobs，运行时不需要云控制平面。

**不是纯六边形**：虽然有端口（`Robot`/`Camera`）与适配器（Feely/Dynamixel/OpenCV），但没有显式的
application/domain 分层、没有依赖注入容器；端口更多是"硬件抽象"，不是"业务核心隔离"。

### 3.5 与六边形 / Clean / DDD 的比较

| 维度     | LeRobot                                                      | 六边形/Clean   | DDD                    |
|----------|--------------------------------------------------------------|----------------|------------------------|
| 核心隔离 | 用注册表隔离"实现"，但领域逻辑仍依赖框架（PyTorch、draccus） | 领域不依赖框架 | 领域模型 + 限界上下文  |
| 端口定义 | 硬件端口 + 工厂端口                                          | 应用端口       | 仓储/服务端口          |
| 适配器   | 设备驱动、Hub、仿真                                          | UI/DB/外部服务 | 仓储实现               |
| 依赖注入 | 配置对象 + 工厂 + 注册表                                     | 构造注入/容器  | 工厂/仓储              |
| 结论     | "工程实用主义的微内核"                                       | 更纯粹但更重   | 不适合快速演进的 ML 库 |

【推断】LeRobot 没有选择更"正统"的六边形/DDD，是因为它的主要复杂度不在业务规则，而在
**硬件/模型/数据的组合爆炸**；注册表 + 工厂正好对症。

---

## 4. 三条"影响面大且难回退"的架构决策

选择标准：**改动的代码面广、对外契约可见、回退需要协调外部生态**。三条分别是数据格式、变换管道、扩展边界；每条对应一份
ADR。

| #  | 决策                                   | 一句话                                     | 回退难点                                                       | ADR                                            |
|----|----------------------------------------|--------------------------------------------|----------------------------------------------------------------|------------------------------------------------|
| A1 | 采用 `LeRobotDataset v3` 文件式格式    | 把 episode 边界从文件名迁移到关系化元数据  | 外部工具、Hub 数据集、训练脚本都按 v3 路径与元数据写死         | [ADR-001](./adr/ADR-001-dataset-v3-format.md)  |
| A2 | 归一化/变换外置为 `Processor Pipeline` | 模型只存纯权重，变换随 checkpoint 单独保存 | 所有旧 checkpoint 需要迁移；训练/推理必须严格共用同一 pipeline | [ADR-002](./adr/ADR-002-processor-pipeline.md) |
| A3 | 注册表 + 命名约定 + 第三方包发现       | 核心不维护扩展清单，靠约定与包前缀发现     | 生态已按 `--policy.type` / `lerobot_*_` 前缀开发，改名即破坏   | [ADR-003](./adr/ADR-003-plugin-registry.md)    |

### 4.1 为什么是这三条，而不是别的

| 候选决策                          | 影响面               | 回退难度                  | 为什么没选为前三                                   |
|-----------------------------------|----------------------|---------------------------|----------------------------------------------------|
| Zenoh 客户端—服务器（PR #4937）   | 大（新增进程/协议）  | 中（可退回 `sync`）       | 属于"新增能力"，不是替换既有契约；`sync` 后端仍在  |
| rustypot 统一电机总线（PR #4672） | 中（`motors/` 内部） | 中（封装在驱动层）        | 对外契约仍是 `MotorsBusBase`；影响面局限于硬件驱动 |
| LanceDB 后端（PR #4541）          | 中（可选 reader）    | 低（可选）                | 是 A1 之上的增量，不是主格式                       |
| Python 3.12+（PR #3023）          | 大（所有用户）       | 低（改 classifiers 即可） | 兼容性基线，不是结构性架构决策                     |
| 最小 base install（PR #3362）     | 大（打包/CI/文档）   | 中（改 pyproject）        | 更偏"打包/依赖治理"，已作为需求决策 D4 分析        |

### 4.2 三条决策的耦合

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart LR
    A1["A1 数据格式 v3<br/>存储契约"] --> A2["A2 Processor Pipeline<br/>变换契约"]
    A2 --> A3["A3 注册表/插件<br/>扩展契约"]
    A1 -->|" episode 元数据<br/>stats 来源 "| A2
    A3 -->|" 第三方策略/硬件<br/>复用 pipeline "| A2
    A3 -->|" reader 注册表<br/>Lance 后端 "| A1
    A2 -->|" step 注册表 "| A3
```

【推断】三者是"数据 → 变换 → 扩展"的递进关系：

- A1 定义"数据长什么样"；
- A2 定义"数据如何变成模型输入/机器人动作"；
- A3 定义"谁来提供新的数据源/变换/模型/硬件"。

A2 是枢纽：它同时依赖 A1 的 `stats` 与 A3 的 `ProcessorStep` 注册表，也是第三方策略复用的关键。

### 4.3 A1 简要还原

- **背景**：v2.1 每 episode 一 Parquet + 一 MP4，百万 episode 时文件数与初始化成本不可接受；DROID
  级数据集无法高效托管/流式。
- **决定**：多 episode 合并进大文件；`meta/episodes/*.parquet` 记录 `dataset_from_index` /
  `dataset_to_index`；视频按相机分片；提供 v2.1→v3 转换脚本。
- **影响面**：`datasets/` 几乎重写（PR #1412 改动 700+ 行主类）；`aggregate`、`video_utils`
  、sampler、可视化、replay、测试夹具全部跟随。
- **详见**：[ADR-001](./adr/ADR-001-dataset-v3-format.md)

### 4.4 A2 简要还原

- **背景**：归一化层嵌在模型权重里（`normalize_inputs.*`），导致 checkpoint 与数据统计绑定、跨机器人复用困难、processor
  逻辑分散在各策略。
- **决定**：`PreTrainedPolicy` 只含纯权重；`PolicyProcessorPipeline` 负责
  normalize/tokenize/device/batch；`RobotProcessorPipeline` 负责机器人侧的动作/观测转换；
  `EnvTransition` 统一数据形状；pipeline 随 checkpoint 保存与加载。
- **影响面**：所有策略的训练/推理入口、checkpoint 格式、Hub 上的旧模型（需迁移脚本）。
- **详见**：[ADR-002](./adr/ADR-002-processor-pipeline.md)

### 4.5 A3 简要还原

- **背景**：策略、机器人、遥操作、相机、环境、数据集后端数量持续增长；全部 in-tree 不可维护，fork
  又会导致生态碎片化。
- **决定**：`draccus.ChoiceRegistry` 注册配置子类；工厂按命名约定懒加载实现类；第三方包按
  `lerobot_policy_` 等前缀自动 import；数据集后端用模块注册表。
- **影响面**：所有 `--*.type` CLI、所有扩展包、所有文档与测试；`policies/factory.py`
  变成"约定即契约"的典型。
- **详见**：[ADR-003](./adr/ADR-003-plugin-registry.md)

---

## 5. 关键数据流与控制流

### 5.1 训练链路

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart LR
    A["CLI 参数<br/>--policy.type=act ..."] --> B["draccus 解析<br/>TrainPipelineConfig"]
    B --> C["DatasetConfig<br/>LeRobotDataset / Streaming"]
    C --> D["采样 + 视频解码<br/>delta_timestamps · EpisodeAwareSampler"]
    D --> E["PolicyProcessorPipeline<br/>normalize · device · batch"]
    E --> F["PreTrainedPolicy<br/>forward / loss"]
    F --> G["optim + scheduler<br/>AMP / FSDP / 梯度累积"]
    G --> H["checkpoint<br/>model.safetensors + policy_preprocessor.json + policy_postprocessor.json"]
    H --> I[("HF Hub")]
```

关键细节：

- **采样**：`EpisodeAwareSampler` 按 episode 采样，`delta_timestamps` 提供时间窗口；流式模式用
  `StreamingLeRobotDataset` 按 rank/worker 分片。
- **预处理**：`PolicyProcessorPipeline` 从 checkpoint 或数据集 `stats` 构造；训练与部署共用同一套
  step。
- **保存**：模型权重与 pipeline 配置分开存；`CheckpointFormat` 还支持 DCP（分布式 checkpoint）与
  safetensors 双写。

### 5.2 部署链路（同步）

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart LR
    A["robot.get_observation()"] --> B["RobotProcessorPipeline<br/>rename · hold · joint reorder"]
    B --> C["PolicyProcessorPipeline<br/>normalize · tokenize · device"]
    C --> D["policy.select_action()<br/>sync"]
    D --> E["postprocessor<br/>unnormalize · relative→absolute"]
    E --> F["robot.send_action()"]
    F --> G["控制环 30 FPS<br/>插值 · hold"]
    G --> A
```

### 5.3 部署链路（RTC / 远程）

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#000000','primaryColor':'#000000','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','secondaryColor':'#000000','secondaryTextColor':'#ffffff','secondaryBorderColor':'#ffffff','tertiaryColor':'#000000','tertiaryTextColor':'#ffffff','tertiaryBorderColor':'#ffffff','lineColor':'#ffffff','textColor':'#ffffff','mainBkg':'#000000','nodeBorder':'#ffffff','clusterBkg':'#000000','clusterBorder':'#ffffff','edgeLabelBackground':'#000000','fontFamily':'Menlo,monospace'}}}%%
flowchart TB
    subgraph CTRLGRP["控制线程"]
        O["抓观测"] --> Q{"缓冲区够用?"}
        Q -->|是| EXEC["执行下一个动作"]
        Q -->|低水位| REQ["发起新请求"]
        EXEC --> O
    end
    subgraph INFGRP["推理侧"]
        REQ --> ENC["编码观测 + 指令"]
        ENC --> NET["Zenoh / 本地 worker"]
        NET --> PRED["policy.predict_action_chunk()<br/>guided / trained RTC"]
        PRED --> MERGE["对齐/拼接<br/>chunk_merge · blending"]
        MERGE --> BUF[("动作缓冲区")]
    end
    BUF --> EXEC
```

关键参数（`docs/source/rtc.mdx`、`remote_inference.mdx`）：

- `refill_seconds`：提前多久请求下一 chunk；
- `chunk_merge`：新 chunk 与旧 buffer 如何拼接（aligned / append / blend）；
- `execution_horizon`：与已执行前缀保持一致的时间步数，典型 8–12；
- `max_guidance_weight`：RTC guidance 强度；
- `inference_delay`：估计的推理延迟步数。

### 5.4 一次 episode 录制

```text
teleop.get_action() → robot.send_action() → 同步采集 obs
  → RobotProcessorPipeline（可选）
  → DatasetWriter：
       data/*.parquet（append 行）
       videos/*.mp4（编码帧）
       meta/episodes/*.parquet（offset/length/task）
  → 完成后 aggregate / push_to_hub
```

录制路径与训练路径共享 `RobotProcessorPipeline` 与 `LeRobotDataset`
契约，避免"采集的数据训练时对不上"。

---

## 6. 质量属性评估

| 质量属性     | 表现 | 支撑结构                                     | 代价                                        |
|--------------|------|----------------------------------------------|---------------------------------------------|
| 可扩展性     | 强   | 注册表 + 插件发现 + 86 extras                | 约定即契约；启动扫描开销                    |
| 可维护性     | 中上 | 分层 + facade + mypy + 分层 CI               | 32 策略/15 硬件仍在主库；import 守卫多      |
| 可测试性     | 中上 | 设备抽象可 mock；processor 纯函数；分层测试  | 真机/仿真/GPU 测试仍需专门环境              |
| 性能（训练） | 中上 | 流式数据、GPU transforms、FSDP/DCP、AMP      | Python 数据管道仍是瓶颈；多 worker 内存上升 |
| 性能（控制） | 中   | sync/RTC/remote 三后端；动作缓冲             | 非硬实时；Python/GIL 限制                   |
| 可用性/容错  | 中   | hold 语义、admission、超时停机               | 远程单客户端；无自动重连/多租户             |
| 安全性       | 中下 | `trust_remote_code` 显式同意；admission 校验 | 自动 import 插件、Hub 自定义代码仍是风险    |
| 可演进性     | 强   | 版本化 envelope、转换脚本、语义化发布        | breaking change 频繁；生态跟随成本高        |
| 可观测性     | 中   | Rerun/Foxglove 可视化、训练日志分阶段计时    | 远程/异步链路分段诊断仍复杂                 |

【推断】LeRobot 在"可扩展性/可演进性"上明显强于"性能/安全"，这与它作为**生态型开源库**
的定位一致：它优先优化"多少人能接入"，而不是"单点跑多快"。

---

## 7. 架构风险与开放问题

| 风险                          | 表现                                                                                | 证据/观察                                                             |
|-------------------------------|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| **单包 + 86 extras 的复杂度** | 用户难以判断安装组合；import 守卫遍布模块                                           | PR #3362；`pyproject.toml`                                            |
| **核心仍然很重**              | 32 个策略、15 个机器人、15 个遥操作都在主库；每个都带测试/文档/CI                   | 目录统计；`AGENTS.md` 的测试分层说明                                  |
| **接口破坏的频率**            | 项目仍标记 `Development Status :: 3 - Alpha`；`backwardcomp.mdx` 记录多轮破坏性变更 | `pyproject.toml` classifiers；PR #777/#1452                           |
| **Python 实时性天花板**       | GIL、阻塞 SDK、序列化开销；远程模式只能是"软实时"                                   | `remote_inference/README.md` 明确 *"not a hard-real-time controller"* |
| **插件安全**                  | `trust_remote_code` 允许执行 checkpoint 自带代码；admission 能降低但不能消除风险    | `docs/source/remote_inference.mdx`；PR #5384                          |
| **协议兼容性**                | Zenoh 版本窗口、消息 envelope 版本、策略/机器人能力声明需要三方对齐                 | `transport/protocol`；`remote_inference/README.md`                    |
| **文档/实现漂移**             | 同一概念在 README、docs、per-policy README 多处描述，容易不一致                     | `docs/source/` 126 个文档文件；多个 `policy_*_README.md`              |
| **测试矩阵成本**              | base/dataset/hardware/viz/gpu + 平台矩阵；full tests 需审批                         | `AGENTS.md`、`.github/workflows/`                                     |
| **元数据一致性**              | v3 的 episode 视图依赖 offset，写入中断/并发容易不一致                              | PR #3807；`streaming_sidecar` 的原子替换设计                          |

这些风险不影响"分层 + 微内核"的判断，但它们解释了为什么项目仍在 Alpha：
**扩展边界越成功，契约维护成本越高**。

---

## 8. 结论

1. **静态结构**：入口/编排/领域/基础设施四层；核心是 `configs` + 工厂 + 注册表；周边是策略/硬件/环境/数据后端插件。
2. **运行时**：默认单进程；可选 Zenoh 客户端—服务器（policy server / env server），服务端是"已有模块 +
   传输包装"，不是独立业务服务。
3. **模式判断**：分层 + 微内核的模块化单体；管道-过滤器体现在
   processor；端口-适配器体现在硬件抽象；不是微服务、不是事件驱动、不是云原生。
4. **关键决策**：数据格式（A1）、变换管道（A2）、扩展边界（A3）——分别对应"存什么、怎么变、谁来扩展"。
5. **总体评价**：LeRobot 的架构是**为生态扩展而优化的**，不是为单点性能或形式纯粹性优化的。理解这一点，才能理解它为什么接受
   86 个 extras、32 个策略目录和频繁的 breaking change。
