[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# 欢迎使用 SniShaper Wiki

SniShaper 是一款专为复杂网络环境设计的本地代理工具。它集成了多种技术，包括 **ECH 注入**、**TLS-RF 分片**、**QUIC 重建连接** 与 **TLS 1.2 会话恢复**。

### 特性
- **五模式覆盖**：从轻量的 `transparent` 到会话恢复的 `migration`。
- **稳定体验**：内置优选 IP 池与 DoH，自动为目标寻找最佳连接路径。

### 快速开始
1. [下载并运行](https://github.com/SnishaperTeam/SniShaper/releases) `SniShaper.exe`。
2. 开启[重新安装证书](Installation-Certificate)（MITM/QUIC 模式必备）。
3. 软件已经内置了一套丰富的官方规则，但你也可以参考 [界面配置指南](GUI-Configuration) 根据实际情况自定义加速规则。

### 文档导航
- **[完整使用指南](Usage-Guide)**：从安装到进阶功能的完整使用方法。
- **[CLI 命令参考](CLI-Reference)**：跨平台 CLI 与 TUI 的全部命令。
- **[代码结构](Code-Structure)**：面向贡献者的仓库结构与数据流。
- **[Linux 软件包](Linux-Packages)**：deb / RPM / AppImage 的安装、升级与卸载。
