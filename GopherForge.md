<picture>
  <source media="(max-width: 655px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-mobile-dark.png">
  <source media="(max-width: 655px)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-dark.png">
  <img src="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner.png" width="100%" alt="GopherForge v2.5.0 · 开源 Go 微服务脚手架与 React 管理台">
</picture>

<p align="center">
  <a href="https://superiorchuo.github.io/gopherforge/"><strong>在线体验</strong></a> &nbsp;·&nbsp;
  <a href="https://superiorchuo.github.io/gopherforge/docs/"><strong>完整文档站</strong></a> &nbsp;·&nbsp;
  <a href="https://superiorchuo.github.io/gopherforge/docs/architecture/gopherforge-system-architecture.html"><strong>v2.5.0 交互架构图</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/releases/tag/v2.5.0"><strong>v2.5.0 发布说明</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/wiki/GopherForge-Wiki"><strong>English guide</strong></a>
</p>

## 你想做什么？

| 任务 | 推荐阅读 |
| --- | --- |
| 在本地启动并完成首次登录 | [快速开始 →](https://github.com/SuperiorChuo/gopherforge/wiki/快速开始) |
| 定位一个接口属于哪个服务 | [服务地图 →](https://github.com/SuperiorChuo/gopherforge/wiki/服务地图) |
| 给公告列表增加筛选条件（前后端全链路） | [二次开发实战 →](https://github.com/SuperiorChuo/gopherforge/wiki/二次开发实战) |
| 规划 Compose / Swarm / Kubernetes Helm 部署与升级 | [部署与升级 →](https://github.com/SuperiorChuo/gopherforge/wiki/部署与升级) · [K8s Helm 手册 →](https://superiorchuo.github.io/gopherforge/docs/reference/kubernetes.html) |
| 排查网关 `403`/探针/RLS/AI 配置等问题 | [故障排查 →](https://github.com/SuperiorChuo/gopherforge/wiki/故障排查) |

## v2.5.0 企业级能力亮点

- **双模 Kubernetes Helm Chart**：`platform/deploy/helm/go-admin-kit/` 支持 `allinone`（6 核合一 `allinone-core`）与 `microservices`（12 独立微服务）（6 核合一 `allinone-core`）一键切换，内置 `cert-manager` 双向 mTLS、HPA、PDB 与 `ServiceMonitor`。
- **全栈 12 服务 `2+` 副本高可用**：`leader.RunSingleton` 选主与 `cc` Redis Pub/Sub Hub 彻底解除 `replicas: 1` 单点限制。
- **零信任与 7/7 PostgreSQL RLS `strict`**：Traefik 边缘 `internal-api-deny`（`403`）、内部 gRPC 双向 mTLS 热轮转 + `GRPC_INTERNAL_TOKEN`，以及全部 7 大业务域强制 `FORCE ROW LEVEL SECURITY`（DefaultDeny）。
- **三大横向引擎企业拓扑**：FreeSWITCH Kamailio 5.8 SBC 集群与实时 VoiceGW / AI Voicebot、AI Agent Kernel v4 + Model Fabric + RAG v2、IM 协议 v2 + 可选 Centrifugo / JetStream + 六端 SDK。

## 第一次体验

用虚构的账号和密码登录[在线演示](https://superiorchuo.github.io/gopherforge/)（内置 15 模块 648 端点零后端模拟）。在 **系统管理 → 用户管理** 查找示例用户「张三」，记下他的角色，再到 **角色管理** 与 **权限诊断** 核对角色编码和权限链路。需要验证真实数据写入或筛选时，请先[启动本地服务](https://github.com/SuperiorChuo/gopherforge/wiki/快速开始)。

## 版本与反馈

本 Wiki 的命令和源码链接以 [v2.5.0](https://github.com/SuperiorChuo/gopherforge/releases/tag/v2.5.0) 为准。v2 使用全新的数据库基线（`000001`–`000104`），已有 v1.x 项目请先阅读[升级说明](https://superiorchuo.github.io/gopherforge/docs/reference/upgrade.html)。

[提交问题](https://github.com/SuperiorChuo/gopherforge/issues/new/choose) · [参与贡献](https://github.com/SuperiorChuo/gopherforge/blob/main/CONTRIBUTING.md) · [报告安全问题](https://github.com/SuperiorChuo/gopherforge/blob/main/SECURITY.md)
