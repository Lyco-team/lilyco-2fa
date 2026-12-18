# 2fa.lilyco42.top · 身份验证与个人信息库

在线：https://2fa.lilyco42.top
UI：lilyco-ui（Clarity 外壳与配色，`@lyco-team/lilyco-ui`，`~/code/lilyco-ui`）
部署：Cloudflare Worker（静态资源 + API 一体），数据在 KV `USERS`（id `536d27f4d2a14c63a51c27832ff82489`）

## 功能

- 账号：用户名 + 密码（首次使用用户名自动注册）
- 两步验证 (2FA)：TOTP（RFC 6238，6 位 / 30 秒，兼容各类验证器 App）+ 8 个一次性恢复码
- 通行密钥 (Passkey / WebAuthn)：作为第二因子或免密码登录
- 个人信息库：登录并再次解锁后，可管理条目（名称 + 任意字段 + 备注），字段可标记为敏感并隐藏显示
- **OAuth / OIDC 提供方**：第三方应用可注册并通过本服务登录（授权码流程 + PKCE + ID Token）。接入文档见 [docs/INTEGRATION.md](docs/INTEGRATION.md)

## 安全设计

| 项 | 做法 |
| --- | --- |
| 账号数据存储 | KV 中 `u:<用户名>` 用 AES-256-GCM 加密（密钥派生自 `SESSION_SECRET`） |
| 密码 | 存 SHA-256 哈希（KV `pw:<用户名>`） |
| 会话 | 无状态 HMAC-SHA256 签名 cookie，7 天，HttpOnly + SameSite=Lax |
| TOTP 防重放 | 已用时间步记入 `otp:<用户>:<步>`，90 秒后自然过期 |
| 限流 | 同一 IP 1 小时内 8 次失败后锁定 |
| 恢复码 | 存哈希，一次性使用 |

> 注意：密码哈希目前是直接 SHA-256（服务端另有 2FA 保护）。如需更严格的离线防护，可升级为 PBKDF2/Argon2。

## 本地开发（快速）

只想在本机用：打开 https://2fa.lilyco42.top 或本地 `index.html` 入口，数据只保存在浏览器里，不需要账号。

## 架构

前端 React 19 + Vite，UI 使用 lilyco-ui 的 Clarity 样式；后端是单个 Cloudflare Worker（`worker/index.ts`），静态资源、API、OAuth/OIDC 端点一体部署，数据存 KV `USERS`。

## 注册与限流

用户名不存在时自动注册。为防滥用：同一 IP 每小时最多注册 5 个账号（`rg:<ip>`）；登录失败同时按 IP（`rl:<ip>`）和用户名（`rlu:<用户名>`）计数，1 小时窗口内 8 次后锁定。

## 部署

部署方式见下方「部署」一节；运行时的访问方式见文件开头。

## 说明

- 主密码或密码忘记无法找回；2FA 验证器丢失时用恢复码。
- 统一账号登录走 lilyco42.top 签发方（`LILYCO_ISSUER`），需在该方登记回调。


## 部署

```sh
npm run build && npx wrangler deploy
```

密钥（仅首次或轮换时）：

```sh
openssl rand -base64 48 | npx wrangler secret put SESSION_SECRET
```

绑定见 `wrangler.jsonc`：`USERS`（KV）、`ASSETS`（前端产物）、`APP_ORIGIN` / `RP_ID` / `RP_NAME`。

## 测试

`~/.buildtmp/2fa-test/e2e.mjs` 是对线上站点跑的端到端脚本（注册 → TOTP → 条目增删改 → 重放拒绝 → 恢复码 → 未登录访问被拒），19 项全部通过。
