# Reality Rotation

Reality Rotation 用于研究 Minecraft 的视角运动：给定当前与目标 yaw/pitch，逐帧计算两个角度增量。

**[下载最新版 v4.1flash-1204](https://github.com/bedkillerspacex-boop/reality-rotation-public/releases/tag/v4.1flash-1204)** · [5层拟人改进与说明](docs/v4.1flash-1204.md)

发行附件为 RTS2 格式的 `model.bin`（14,179 个网络参数，56,736 字节）和公开评测摘要 `metrics.json`。权重需要兼容 RTS2 的运行时，不能直接使用旧 RTD1 解码器。公开发行不包含运行时、演示网页或原始录制。

| 文档 | 内容 |
| --- | --- |
| [v4.1flash-1204 拟人版](docs/v4.1flash-1204.md) | 5 层生物力学拟人训练、弧度与钟形速度改进 |
| [v4.1-1201 正式版](docs/v4.1-1201.md) | 输入输出、两段定位、评测和限制 |
| [预览版使用说明](docs/preview.md) | 旧 RTD1 预览版的定位与回放 |
| [预览版指标](docs/evaluation.md) | 旧权重的评测口径 |
| [录制与数据质量](docs/recording.md) | 人工录制、连续帧与会话划分 |
| [版本与兼容性](CHANGELOG.md) | 版本历史 |

[旧版 v4.1-1201-preview](https://github.com/bedkillerspacex-boop/reality-rotation-public/releases/tag/v4.1-1201-preview) 保留。仓库只存放文档，模型附件在 Releases 的 **Assets** 下。
