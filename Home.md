# QixinBot 文档中心

自研 OneBot 11 机器人框架：Go 宿主 + 多语言插件子进程（JSON-RPC over stdio），
WebUI 控制台，签名插件包，共享运行时宿主（cohost）。

## 手册

| 页面 | 内容 |
|---|---|
| [插件手册](Plugin) | 从零写一个插件：快速开始、manifest、权限、能力、工具、踩坑清单 |
| [API 参考](API) | 插件 ↔ 宿主的全部 RPC 方法、WebUI HTTP 接口 |
| [部署与运维](Deploy) | 构建检查、安全边界、进程管理、自愈机制、排错五分钟 |
| [架构说明](Architecture) | 分层设计、关键机制、并发模型 |
| [包格式 ANZU](ANZU) | .anzu 包结构、签名、meta |

## 设计与记录

| 页面 | 内容 |
|---|---|
| [cohost 设计](Cohost-Design) | 共享宿主的设计与实测数据 |
| [cohost 下一步](Cohost-NEXT) | 池化路线与状态机 |
| [浸泡记录](Cohost-Soak) | 浸泡测试的采集与复查清单 |
| [协议说明](Protocol) | stdio JSON-RPC 帧格式 |
| [需求清单](Requirements) | 框架需求追踪 |

## 周边

| 页面 | 内容 |
|---|---|
| [PC 管家](PC) | pc 插件：远程操作电脑 |
| [PC 交接](PC-Handoff) | pc 插件交接文档 |
| [SnowLuma](Snowluma) | 协议端对接 |
