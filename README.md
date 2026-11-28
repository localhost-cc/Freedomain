<div align="center">

# localhost.cc

**为开发者、学生和创作者免费提供属于自己的域名与 DNS 管理服务。**

*A free subdomain and DNS platform for developers, students, and creators.*

[![Website](https://img.shields.io/badge/website-localhost.cc-22c55e?style=flat-square)](https://localhost.cc)
[![Free](https://img.shields.io/badge/free%20to%20use-22c55e?style=flat-square)](https://localhost.cc)
[![No Credit Card](https://img.shields.io/badge/no%20credit%20card-22c55e?style=flat-square)](https://localhost.cc)

[官网](https://localhost.cc) · [使用文档](https://localhost.cc/docs) · [API 文档](https://localhost.cc/api-keys) · [服务条款](https://localhost.cc/tos) · [隐私政策](https://localhost.cc/privacy)

</div>

---

## 平台介绍

localhost.cc 是一个自助式子域名分配与 DNS 管理平台。用户可以在 `localhost.cc` 下认领一个可用的二级名称，例如 `yourname.localhost.cc`，并通过网页控制台或 API 管理解析记录。

平台适合个人作品集、项目演示、开发环境、API 服务、Webhook 和各类学习项目。认领与日常使用免费，无需信用卡，也不要求企业资料。

> localhost.cc 采用一个根域、每个用户独立二级名称的分配方式。`api.yourname.localhost.cc` 等更深层名称通过用户自己的 DNS 记录管理，不再作为独立子域重复分配。

## 基础设施与关系说明

本服务运行于野草云服务器。首页不再展示赞助商，也不将服务器或 DNS 基础设施提供商表述为赞助方。

localhost.cc 独立运营，仅将 Cloudflare 作为 DNS 解析基础设施提供商。localhost.cc 与 Cloudflare 不存在赞助、隶属、合作、背书、授权或其他关系；Cloudflare 不为本平台提供赞助，也不是本项目的合作方。

## 用户与使用规模

截至 2026-11-28，平台共有 5,542 个注册账号，其中 4,744 个用户有过子域认领记录，2,721 个用户当前在 localhost.cc 拥有有效认领子域；当前有效子域共 3,033 个。注册账号包含大量注册后未继续使用的账号，因此官网使用“有认领记录用户”展示实际服务规模，而不是直接展示注册账号总数。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 免费子域 | 在 `localhost.cc` 下认领可用的二级名称 |
| DNS 管理 | 自助管理 A、AAAA、CNAME、TXT、MX 等记录与 TTL |
| 多级解析 | 在已认领子域下配置 `api`、`mail` 等更深层名称 |
| REST API | 使用个人 API Key 编程式管理域名与解析 |
| 幂等写入 | DNS API 支持 `X-Idempotency-Key`，避免重复提交 |
| 多语言 | 简体中文、繁体中文、English、日本語、Русский、Español |
| 账号安全 | 邮箱验证、会话管理、注销邮件确认与审计记录 |
| 账号注销 | 可申请注销账号，设有 7 天冷却期 |
| 滥用治理 | 提供举报入口，违规账号封禁时同步清理上游与数据库解析 |

## 快速开始

1. 打开 [localhost.cc](https://localhost.cc)，使用邮箱或 GitHub 登录。
2. 在控制台输入想要的前缀并确认认领。
3. 添加 A、AAAA、CNAME、TXT 或 MX 等解析记录。
4. 等待 DNS 生效后，即可将项目部署到自己的域名。

API 使用说明与请求示例请查看站内 [API 文档](https://localhost.cc/api-keys)。

## 安全与隐私

- 用户密码使用 bcrypt 单向哈希存储。
- 全站启用 HTTPS，并按记录类型控制可写内容。
- DNS 提供商凭据加密存储，不向前端返回明文。
- DNS 变更具备幂等保护、失败重试与操作审计。
- 封禁流程先清理 DNS 提供商记录，再删除平台数据库中的解析与子域。
- 不出售用户数据，不接入广告追踪。

详细规则请参阅 [隐私政策](https://localhost.cc/privacy) 与 [服务条款](https://localhost.cc/tos)。

## 滥用举报与安全披露

- 滥用举报：[localhost.cc/abuse](https://localhost.cc/abuse)
- 联系邮箱：[Hi@hello.ws](mailto:Hi@hello.ws)
- 安全披露：请发送邮件至 `Hi@hello.ws`，并在标题中加入 `[SECURITY]`。

## Public Suffix List

localhost.cc 已向 [Public Suffix List](https://github.com/publicsuffix/list/pull/3689) 提交 PRIVATE 段申请，用于让浏览器和客户端按真实的用户管理边界处理 Cookie、来源与证书。当前申请仍在审核中。

## 关于本仓库

本仓库是 localhost.cc 的官方介绍页，不公开平台源码。产品文档、API 文档与帮助中心均在 [localhost.cc](https://localhost.cc) 站内维护。

---

**让每个项目都有一个容易记住、可以自由配置的网络地址。**
