# Sentinel Guard

Windows 桌面网络与主机事件分析工具。Rust 服务收集和处理会话与主机元数据，使用 SQLite 保存事件与审计信息，Tauri 和 React 提供告警、时间线和关联图视图。仓库包含 GitHub `internet-` 项目中的 Rust/Tauri 版本。

## 开发

安装 Rust、Visual Studio C++ Build Tools、WebView2、Node.js 和 pnpm。进入 `frontend` 运行 `pnpm install --frozen-lockfile`。回到仓库根目录后执行 `cargo test --workspace` 运行 Rust 测试。前端可以在 `frontend` 目录独立执行 `pnpm test`。

运行桌面端时，在 `apps/desktop` 安装 Tauri CLI 依赖后执行 `pnpm exec tauri dev`。
