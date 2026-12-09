# LeRobot 关键需求决策与架构还原

> 还原 **LeRobot（Hugging Face Robotics Library）** — <https://github.com/huggingface/lerobot> 的关键需求决策与架构决策。

## 1. 项目与证据基线

| 项目     | 值                                                                                          |
|----------|---------------------------------------------------------------------------------------------|
| 仓库     | `huggingface/lerobot`                                                                       |
| 当前版本 | `0.7.1`（`pyproject.toml`），最新 tag `v0.7.0`（2026-11-05）                                |
| 首次提交 | 2024-01-26                                                                                  |
| 规模     | 29.3k stars / 6.2k forks / 1083 open issues；`src/lerobot` 693 个 Python 文件、约 22.1 万行 |
| 模块规模 | 32 个策略目录、15 个机器人目录、15 个遥操作目录、11 个仿真集成、86 个 optional extras       |
| 提交量   | 2014 commits；前五贡献者合计约 1000 commits                                                 |
| 安装入口 | 23 个 `lerobot-*` CLI（`pyproject.toml [project.scripts]`）                                 |

证据类型与引用约定：

- **代码/文档**：相对仓库根的路径，例如 `src/lerobot/robots/robot.py`。
- **提交**：`<短哈希> <PR 号>`，例如 `f55c6e89f (#1412)`。
- **PR 描述**：通过 `gh pr view <号>` 读取，文中标注 PR 号与合并日期。
- **文档**：`docs/source/*.mdx` 是随代码发布的权威设计说明。

复核命令（在本地仓库执行）：

```bash
git log --oneline --grep='Dataset v3' -i
gh pr view 1412 --json title,body,mergedAt
sed -n '1,120p' docs/source/lerobot-dataset-v3.mdx
```

## 2. 交付物

| 文件                                                                       | 内容                                                  |
|----------------------------------------------------------------------------|-------------------------------------------------------|
| [`01-requirements-decisions.md`](./01-requirements-decisions.md)           | 五条关键需求决策：约束、备选、取舍理由、代价与证据    |
| [`02-architecture.md`](./02-architecture.md)                               | 模块/服务划分图、架构模式判断、三条架构决策概览与证据 |
| [`adr/ADR-001-dataset-v3-format.md`](./adr/ADR-001-dataset-v3-format.md)   | ADR：数据集 v3 文件式格式                             |
| [`adr/ADR-002-processor-pipeline.md`](./adr/ADR-002-processor-pipeline.md) | ADR：Processor Pipeline 与归一化外置                  |
| [`adr/ADR-003-plugin-registry.md`](./adr/ADR-003-plugin-registry.md)       | ADR：注册表 + 命名约定 + 第三方包发现的扩展边界       |

## 3. 一页结论

LeRobot 的演进主线不是"做一个更强的策略模型"，而是**把机器人学习变成可共享、可组合、可复现的软件栈**
。它围绕三件事建立了稳定契约：

1. **数据契约**：`LeRobotDataset v3`（Parquet + MP4 + 关系化元数据）把"数据集"从文件目录升级为可流式、可索引、可托管在
   Hub 上的格式，代价是 v2→v3 的破坏性迁移。
2. **变换契约**：`Processor Pipeline` 把归一化、tokenize、设备放置、动作空间转换从模型权重中剥离，用
   `EnvTransition` 统一机器人/策略两侧的数据形状，代价是所有旧 checkpoint 需要迁移。
3. **扩展契约**：`draccus.ChoiceRegistry` + 命名约定 + `importlib.metadata`
   自动发现，把策略、机器人、遥操作、相机、环境、数据集后端都变成"可插拔的配置子类"，使核心仓库不必吞下整个生态。

架构上，它最接近**分层 +
微内核（注册表式插件）的模块化单体**；"客户端—服务器"（Zenoh）只是可选的运行时形态，而不是微服务化改造。

## 4. 阅读顺序建议

先读 `01` 理解"为什么这样取舍"，再读 `02` 的划分图与模式判断，最后用三份 ADR
核对"如果是我，会不会推翻它"。

## 5. 关键证据索引

| 结论                                       | 主要证据                                                                                |
|--------------------------------------------|-----------------------------------------------------------------------------------------|
| 数据集 v3 是文件式格式，服务百万 episode   | PR #1412；`docs/source/lerobot-dataset-v3.mdx`；`docs/source/porting_datasets_v3.mdx`   |
| v2.1 → v3 是破坏性迁移，提供转换脚本       | PR #1412；`src/lerobot/datasets/v30/convert_dataset_v21_to_v30.py`                      |
| 归一化从模型权重剥离为 pipeline            | PR #1452；`docs/source/backwardcomp.mdx`；`src/lerobot/processor/`                      |
| 扩展靠注册表 + 命名约定 + 包名前缀         | PR #807 / #2308 / #2687 / #3823 / #4541；`policies/factory.py`；`utils/import_utils.py` |
| 基础安装被压到约 15 个依赖                 | PR #3362；`docs/source/installation.mdx`；`pyproject.toml`                              |
| 最低 Python 3.12                           | PR #3023；`pyproject.toml`                                                              |
| 远程推理走 Zenoh，且非硬实时               | PR #4937；`docs/source/remote_inference.mdx`；`src/lerobot/remote_inference/README.md`  |
| 仿真统一为 `LocalVectorEnv`，可本地/服务化 | PR #4888；`docs/source/simulation.mdx`                                                  |
| 电机总线统一为 rustypot                    | PR #4672；`src/lerobot/motors/`                                                         |
| 硬件抽象从外形改为能力                     | PR #777；`src/lerobot/robots/robot.py`                                                  |

## 6. 复现与核对

在本地仓库执行：

```bash
cd /Users/jun/code/open-src/embodyAI/lerobot
git log -1 --format='%H %ad %s' --date=short
git rev-list --count HEAD
git shortlog -sn HEAD | head -10
gh pr view 1412 --json title,body,mergedAt
gh pr view 1452 --json title,body,mergedAt
gh pr view 3362 --json title,body,mergedAt
gh pr view 4937 --json title,body,mergedAt
find src/lerobot -name '*.py' | wc -l
ls -d src/lerobot/policies/*/ | wc -l
ls -d src/lerobot/robots/*/ | wc -l
```

统计口径说明：

- "策略目录 32 个"包含 `policies/common/`；实际 `@PreTrainedConfig.register_subclass` 注册的是 31 个。
- "仿真集成 11 个"指 `sim/integrations/*.py` 中除 `__init__.py`、`utils.py` 外的模块。
- "86 个 extras"是 `pyproject.toml` 中 `[project.optional-dependencies]` 的条目数，包含内部复用的
  `*-dep` 组合。

## 7. 写作边界

- 以本地快照为准；上游 `main` 在之后可能继续演进。
- PR 描述通过 `gh pr view` 读取；**没有**逐一分析 GitHub issue 线程中的争论，干系人冲突部分主要依据
  PR 描述、文档明示取舍与架构约束推断，文中已用【推断】标注。
- PR #1412 的 benchmark 为项目自测，本报告未做第三方复现；结论按"项目方声称"引用。
- 代码行数、目录数、extras 数随版本变化，阅读时请以"复现与核对"命令的输出为准。
