[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# 欢迎使用 SniShaper Wiki

SniShaper 是一款专为复杂网络环境设计的本地代理工具。它集成了多种技术，包括 **ECH 注入**、**TLS-RF 分片**、**QUIC 重建连接** 以及 **Server模式轻量中转**。

### 特性
- **六模式覆盖**：从轻量的 `transparent` 到高级的 `server` 转发。
- **稳定体验**：内置优选 IP 池与 DoH，自动为目标寻找最佳连接路径。

### 快速开始
1. [下载并运行](https://github.com/coolapijust/snishaper/releases) `snishaper.exe`。
2. 开启[重新安装证书](Installation-Certificate)（MITM/QUIC 模式必备）。
3. 软件已经内置了一套丰富的官方规则，但你也可以参考 [界面配置指南](GUI-Configuration) 根据实际情况自定义加速规则。

---

> [!TIP]
> 建议配合 [SniViewer](https://github.com/coolapijust/SniViewer) 测试目标站点的联通性。
