# Reality Rotation

Reality Rotation 是一个用于研究 Minecraft 视角运动的小模型。给定当前视角与目标，它逐帧预测水平（yaw）和俯仰（pitch）角增量。

**[下载 v4.1-1201-preview](https://github.com/bedkillerspacex-boop/reality-rotation-public/releases/tag/v4.1-1201-preview)**。发行版提供 RTD1 格式的 `model.bin`（2,122 个参数，8,540 字节）和 `metrics.json`（评测摘要）。这是模型权重，不是可双击运行的程序，也不包含网页或客户端。

| 文档 | 内容 |
| --- | --- |
| [预览版使用说明](docs/preview.md) | 一次定位偏差的正负号、二次定位和回放倍速 |
| [指标与性能](docs/evaluation.md) | 真人留出集、静态目标到点测试、实测耗时和内存口径 |
| [录制与数据质量](docs/recording.md) | 人工录制、连续帧与会话划分 |
| [版本与兼容性](CHANGELOG.md) | 此次改动、历史客户端文档的适用范围 |

本仓库仅存放公开文档。模型权重在 Releases 的 **Assets** 下；GitHub 自动生成的 **Source code** 压缩包只包含文档。原始个人录制不公开。
