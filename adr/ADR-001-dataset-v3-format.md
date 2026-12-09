# ADR-001：采用 LeRobotDataset v3 文件式格式作为跨项目数据契约

| 字段     | 值                                                                                                                                            |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| 状态     | 已接受（Accepted），自 `lerobot 0.4.0` 起生效                                                                                                 |
| 日期     | 2025-09-15 合并（PR #1412，2025-06-30 创建）                                                                                                  |
| 决策范围 | `src/lerobot/datasets/`、Hub 数据集布局、训练/录制/回放/可视化全链路                                                                          |
| 相关决策 | 与 [ADR-002](./ADR-002-processor-pipeline.md) 同属 v0.4.0 的"契约重构"批次；与 [ADR-003](./ADR-003-plugin-registry.md) 共享"注册表式后端"思路 |
| 证据     | 提交 `f55c6e89f`；PR #1412；`docs/source/lerobot-dataset-v3.mdx`；`docs/source/porting_datasets_v3.mdx`                                       |

---

## 1. 背景

### 1.1 问题陈述

LeRobot 的目标是让机器人数据"像 CV 数据集一样可共享"。但在 v2.1 中，数据集的组织方式是**一个 episode
一组文件**：

```text
dataset/
├── meta/
│   ├── episodes.jsonl          # 每个 episode 一行
│   ├── episodes_stats.jsonl
│   ├── tasks.jsonl
│   └── info.json
├── data/
│   └── chunk-000/
│       ├── episode_000000.parquet
│       ├── episode_000001.parquet
│       └── ...
└── videos/
    └── chunk-000/
        └── camera_key/
            ├── episode_000000.mp4
            └── episode_000001.mp4
```

这套布局在小规模数据上很直观：一个文件就是一个 episode，目录即索引，调试简单。但当数据规模上去后，它有三个硬问题：

1. **文件数随 episode 线性增长**。一个 76,000 条轨迹的数据集（DROID）至少产生 76,000 个 Parquet +
   76,000 × 相机数 个 MP4，再加元数据。对象存储的 LIST/GET 请求数、文件系统 inode、下载并发都会成为瓶颈。
2. **初始化必须读全量元数据**。`episodes.jsonl` 逐行解析，episode 越多启动越慢；训练开始前的等待时间随数据量增长。
3. **无法高效流式/随机访问**。每个小文件都要单独打开、单独解码；跨 episode 的 batch 采样要频繁切换文件句柄。

这不是"代码写得不好"，而是**文件系统布局与数据规模不匹配**。PR #1412 的原话是：

> "LeRobotDatasetv3 is an upgrade to the dataset infrastructure that significantly improves
> performance and scalability. **Key idea**: Move from episodic file system to files containing
> chunked episodes."

### 1.2 业务与生态背景

- **Hub 是分发后端**：官方数据集托管在 `huggingface.co/lerobot`，用户用
  `LeRobotDataset("lerobot/aloha_mobile_cabinet")` 直接加载。
- **要接住外部大数据**：DROID 1.0.1 是 1.7 TB（RLDS）/ 8.7 TB（原始），2048 个 TFRecord shard，76,000+
  条轨迹；Open X-Embodiment 等数据也以 RLDS/TFRecord 为主。LeRobot 需要一条"把外部大数据移植进来"的路径。
- **要支持流式训练**：不能要求用户先下载完整数据集；Hub 上按需读取 Parquet 行组和 MP4 字节区间。
- **要保留 episode 语义**：用户仍然要能"取第 0 个 episode 的第 100 帧"，不能因为底层是大文件就丢失
  episode 边界。

---

## 2. 驱动力（质量属性）

| 质量属性   | 具体目标                        | 量化/可检验形式                                     |
|------------|---------------------------------|-----------------------------------------------------|
| 可扩展性   | 支持百万级 episode              | 文件数与 episode 数解耦；v3 按固定大小切 shard      |
| 初始化性能 | 启动时间不随 episode 数线性恶化 | 元数据用 Parquet 列式读取，只读需要的列             |
| 访问性能   | 随机访问样本的吞吐不劣于 v2.1   | PR #1412 benchmark 的 "Access Rate (samples/sec)"   |
| 内存       | 不全量加载数据                  | PyArrow memory-map；按 row group 裁剪               |
| 可移植性   | 能承载 DROID 级外部数据         | `examples/port_datasets/` 的 SLURM + datatrove 脚本 |
| 可流式     | 训练时不下载完整 payload        | `StreamingLeRobotDataset` + MP4 sidecar             |
| 可兼容     | 旧数据有迁移路径                | `convert_dataset_v21_to_v30.py`                     |
| 可诊断     | episode 级元数据可查询          | `dataset.meta.episodes` 是 pandas DataFrame         |

---

## 3. 选项

### 选项 A：维持 v2.1（每 episode 一文件）

- **优点**：零迁移；目录即索引；单 episode 损坏不影响其他；调试直观。
- **缺点**：文件数 O(episodes × 相机数)；大规模初始化慢；流式困难；对象存储请求成本高。
- **适用**：只做小规模教学/实验。与"承载 DROID、百万 episode"的目标直接冲突。

### 选项 B：采用 RLDS / TFRecord 作为主格式

- **优点**：与 Open X-Embodiment 生态一致；已有大量数据；TFDS 提供 shard/流水线。
- **缺点**：与 PyTorch 训练栈、Hub 预览、浏览器可视化不匹配；视频随机访问弱；需要 TensorFlow 依赖；LeRobot
  的"纯 PyTorch、Python-native"定位会被稀释。
- **结论**：作为**导入源**而不是**主格式**。`porting_datasets_v3.mdx` 的 DROID 路径正是"从 RLDS 读、写成
  v3"。

### 选项 C：每机器人自定义 schema

- **优点**：录制端最灵活，厂商不需要改。
- **缺点**：无法共享、无法统一训练、Hub 上无法比较；每个策略都要写适配层。
- **结论**：与"共享"目标矛盾，直接排除。

### 选项 D：以 LanceDB 作为唯一格式

- **优点**：对象存储上的列式随机访问、索引、版本化；适合超大规模。
- **缺点**：引入较重后端依赖；Hub 原生预览/工具链不支持；社区可视化需要重建；格式锁定风险高。
- **结论**：作为**可选 reader**（PR #4541 的 reader 注册表，`lerobot[lancedb]`），而不是默认格式。这个"默认
  Parquet+MP4、可选 Lance"的组合本身就是一次分层设计。

### 选项 E：v3 文件式 + 关系化元数据（选中）

- **核心**：多 episode 合并进大文件；episode 边界、长度、任务、统计写入 `meta/episodes/*.parquet`；用户
  API 仍是 episode 级。
- **优点**：文件数与 episode 数解耦；Parquet 列式/内存映射；视频可按字节区间流式；元数据可查询；与 Hub
  兼容。
- **缺点**：见"后果"。

### 选项对比

| 维度         | A v2.1 | B RLDS | C 自定义 | D LanceDB | E v3           |
|--------------|--------|--------|----------|-----------|----------------|
| 百万 episode | 差     | 中     | 差       | 好        | 好             |
| Hub 原生体验 | 好     | 差     | 差       | 差        | 好             |
| 迁移成本     | 0      | 高     | 0        | 高        | 中（提供脚本） |
| 视频流式     | 差     | 差     | 差       | 中        | 好             |
| 生态兼容     | 好     | 好     | 差       | 中        | 好             |
| 实现复杂度   | 低     | 中     | 低       | 高        | 中高           |

---

## 4. 决定

采用 **LeRobotDataset v3.0**：

### 4.1 目录布局

```text
dataset/
├── meta/
│   ├── info.json                     # 规范 schema、FPS、codebase_version、路径模板
│   ├── stats.json                    # 全局特征统计（mean/std/min/max），用于归一化
│   ├── tasks.parquet                 # 任务文本 → 整数 ID
│   └── episodes/
│       └── chunk-000/
│           └── file-000.parquet      # episode 级元数据（长度、任务、偏移）
├── data/
│   └── chunk-000/
│       └── file-000.parquet          # 多 episode 的逐帧表格数据
└── videos/
    └── <camera_key>/
        └── chunk-000/
            └── file-000.mp4          # 多 episode 的视频分片
```

### 4.2 三个支柱

1. **表格数据（Parquet）**：低维、高频信号（state、action、timestamp）按行存储；PyArrow 内存映射；按 row
   group 裁剪。
2. **视觉数据（MP4）**：同 episode 的帧连续编码；按相机分片；每集写入时强制一个 Parquet row group（PR
   #3807），保证 episode 级读取的局部性。
3. **元数据（JSON/Parquet）**：`info.json` 存 schema 与路径模板；`episodes/*.parquet` 存
   `dataset_from_index` / `dataset_to_index`、长度、任务索引；`stats.json` 存归一化统计。

### 4.3 关键设计原则

> "A core v3 principle is **decoupling storage from the user API**: data is stored efficiently (few
> large files), while the public API exposes intuitive episode-level access."

因此：

- 用户仍写 `dataset[100]`、`dataset.meta.episodes[0]`；
- 内部通过元数据把"全局帧索引"映射到"文件 + 行区间"；
- 文件切分大小可配置（benchmark 覆盖 10/50/100/250/500/1000 MB）；
- 路径模板写在 `info.json`，而不是散落在代码里。

### 4.4 配套能力

| 能力                | 实现                                                               |
|---------------------|--------------------------------------------------------------------|
| v2.1 → v3 转换      | `src/lerobot/datasets/v30/convert_dataset_v21_to_v30.py`           |
| 大规模移植（DROID） | `examples/port_datasets/port_droid.py` + SLURM 分片/聚合/上传脚本  |
| 数据集聚合          | `src/lerobot/datasets/aggregate.py`                                |
| 流式训练            | `StreamingLeRobotDataset` + `streaming_sidecar.py`（MP4 索引 NPZ） |
| 可选 LanceDB        | `lance_backend.py` + `storage.py` 的 reader 注册表（PR #4541）     |
| 奖励分数            | `scores/<name>.parquet`，不修改 `data/`（PR #4554/#5457）          |
| 浏览器可视化        | Hub 上的 LeRobot Dataset Visualizer                                |

---

## 5. 实现映射

| 文件/模块                                                      | 作用                                                            |
|----------------------------------------------------------------|-----------------------------------------------------------------|
| `src/lerobot/datasets/lerobot_dataset.py`                      | `LeRobotDataset` 主类；episode 访问、视频解码、delta_timestamps |
| `src/lerobot/datasets/dataset_metadata.py`                     | `LeRobotDatasetMetadata`；`CODEBASE_VERSION`、episode 元数据    |
| `src/lerobot/datasets/dataset_reader.py` / `dataset_writer.py` | 读写抽象；v3 布局                                               |
| `src/lerobot/datasets/storage.py`                              | 存储格式注册表；`register_dataset_reader("lance", ...)`         |
| `src/lerobot/datasets/streaming_dataset.py`                    | 流式读取；按 rank/worker 分片                                   |
| `src/lerobot/datasets/streaming_sidecar.py`                    | MP4 索引 sidecar 的构建/缓存/发布                               |
| `src/lerobot/datasets/aggregate.py`                            | 多数据集合并与元数据校验                                        |
| `src/lerobot/datasets/scores.py`                               | 奖励分数读写                                                    |
| `src/lerobot/datasets/v30/convert_dataset_v21_to_v30.py`       | 迁移脚本                                                        |

---

## 6. 后果

### 6.1 正面

- **规模能力**：文件数与 episode 数解耦，DROID 级数据可移植、可训练。
- **启动与访问**：Parquet 列式读取 + row group 裁剪，初始化不再解析全量 JSONL。
- **流式**：训练可以直接从 Hub 读 Parquet 行组和 MP4 字节区间，不需要完整下载。
- **可扩展后端**：storage reader 注册表让 Lance 等格式可以并存，而不改用户 API。
- **统一工具链**：聚合、编辑、可视化、评分都建立在同一布局上。

### 6.2 负面

- **破坏性迁移**：v2.1 数据集必须转换；`backwardcomp.mdx` 之外还有大量社区脚本需要更新。
- **元数据复杂度**：episode 视图靠偏移量重建；一旦元数据与文件不一致，错误比"文件缺失"更难定位。
- **写入复杂度**：录制时要维护跨 episode 的文件切分、row group、视频编码顺序；并发写入/断点续录更容易出错（PR
  #3807 专门修 row group 约束）。
- **工具链同步成本**：replay、visualize、edit、aggregate、sampler、测试夹具都要跟着改；PR #1412 一次改动
  700+ 行主类并删除旧版转换脚本。
- **格式锁定**：外部工具一旦按 v3 路径模板写死，后续演进要协调整个生态。

### 6.3 迁移路径

1. 用 `convert_dataset_v21_to_v30.py` 转换本地/Hub 数据集；
2. 用 `examples/backward_compatibility/replay.py` 验证旧 episode 能正确回放；
3. 重新训练或迁移策略（若策略依赖旧特征名/单位，还需配合 `rename_map` 与单位转换）；
4. 大团队用 `examples/port_datasets/` 的 SLURM 脚本并行转换与上传。

---

## 7. 验证

- **PR #1412 自带 benchmark**：对比 v2.1 与六种 v3 视频文件大小（10/50/100/250/500/1000
  MB），指标为下载时间、元数据初始化时间、访问速率、内存。结论是 v3 在部分文件大小下"on-par or
  better"，且能支撑更大数据集。
- **测试**：`tests/datasets/test_datasets.py`、`test_aggregate.py`、`test_delta_timestamps.py`、
  `test_sampler.py` 等大改；新增 DROID 移植脚本的端到端验证。
- **真实数据**：DROID 100 条样本与全量 1.7 TB 的移植；`lerobot/*` 官方数据集全部转换。
- **持续回归**：后续 PR #3807（row group 约束）、#3917（disk-less 流式）、#4541（reader
  注册表）、#4874（streaming num_workers）都在同一契约上迭代。

---

## 8. 什么情况下会推翻它

| 触发条件                                                                                           | 可能的替代                                                                     |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| 对象存储原生列式格式（Lance/Vortex/Delta）成为 Hub 的事实标准，且随机访问/流式显著优于 Parquet+MP4 | 把 v3 降级为"导出格式"，主格式改为 Lance/Vortex；reader 注册表已经为此留了口子 |
| 视频编解码被神经编解码/帧索引格式取代（如更高效的 latent 存储）                                    | 替换 MP4 支柱，保留 Parquet + 元数据；需要新版本号与迁移脚本                   |
| 单文件过大导致 Hub 预览/下载/CI 不可用                                                             | 调整 shard 大小策略或引入分层索引；不回退到 per-episode                        |
| 外部生态普遍拒绝迁移，社区工具长期停留在 v2.1                                                      | 维护双 reader 一段时间；但主格式不会回退，因为规模目标不变                     |
| 元数据一致性事故频发，offset 模型被证明不可靠                                                      | 引入更强的 manifest/校验和；或改用内容寻址（如 Lance 的版本化）                |

**判断**：只要"百万 episode + Hub 托管 + 流式训练"这三个目标不变，v2.1 就不可能回退；真正可能变的是
**底层列式/视频格式**，而不是"文件式 + 关系化元数据"这个原则。

---

## 9. 参考

- PR #1412 "Dataset v3"：<https://github.com/huggingface/lerobot/pull/1412>
- `docs/source/lerobot-dataset-v3.mdx`
- `docs/source/porting_datasets_v3.mdx`
- `docs/source/training_dataset_streaming.mdx`
- `docs/source/backwardcomp.mdx`
- 提交 `f55c6e89f`、`58ccc0150`（#3807）、`ca69a2068`（#3917）、`fa048804d`（#4541）
