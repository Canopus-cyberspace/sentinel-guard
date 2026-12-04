# Sentinel Guard

Windows 桌面网络与主机事件分析工具。Rust 服务收集和处理会话与主机元数据，使用 SQLite 保存事件与审计信息，Tauri 和 React 提供告警、时间线和关联图视图。仓库包含 GitHub `internet-` 项目中的 Rust/Tauri 版本。

## 会话归并与进程归因

[会话归并器](crates/capabilities/src/network_observations.rs)把规范化的包元数据聚合成流、会话和进程归因三类记录。哈希键直接使用 IP 地址、端口、协议和方向类型，避免每个包为查表构造地址和协议字符串。结果按首次遇到流的顺序发出，同一流和会话通过 ID 互相引用。

- 会话时段使用同一流的最早和最晚时间戳，容忍包记录以不同顺序到达。
- 任一包标记异常时，降低整条流的质量分并传至会话。计数使用饱和加法。
- 对入站流，以目的端地址和端口作为进程的本地端点。进程归因来自元数据关联，保留置信度和采集可见性限制。

## 开发

安装 Rust、Visual Studio C++ Build Tools、WebView2、Node.js 和 pnpm。进入 `frontend` 运行 `pnpm install --frozen-lockfile`。回到仓库根目录后执行 `cargo test --workspace` 运行 Rust 测试。前端可以在 `frontend` 目录独立执行 `pnpm test`。

运行桌面端时，在 `apps/desktop` 安装 Tauri CLI 依赖后执行 `pnpm exec tauri dev`。

会话处理可单独复现，无需启用抓包或管理员权限。

```sh
cargo test --locked -p sentinel-capabilities network_observations
```

在 WSL 中用 `cargo test --locked -p sentinel-capabilities` 完整复测，222 项测试通过。
