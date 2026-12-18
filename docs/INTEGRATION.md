# 接入文档 · 2fa.lilyco42.top

用 2fa.lilyco42.top 登录你的应用。标准 **OAuth 2.0 授权码流程 + PKCE (S256) + OpenID Connect**。

## 端点

| 用途 | URL |
| --- | --- |
| Issuer | `https://2fa.lilyco42.top` |
| 发现文档 | `https://2fa.lilyco42.top/oauth/.well-known/openid-configuration` |
| 授权 | `https://2fa.lilyco42.top/oauth/authorize` |
| 令牌 | `https://2fa.lilyco42.top/oauth/token` |
| 用户信息 | `https://2fa.lilyco42.top/oauth/userinfo` |
| 公钥 | `https://2fa.lilyco42.top/oauth/jwks.json` |

## 1. 注册应用

登录 https://2fa.lilyco42.top →「账户对接」→ 新建应用，填写名称和回调地址。
得到 `client_id` 和 `client_secret`（**只显示一次**）。

## 2. 发起授权

前端把用户重定向到：

```
https://2fa.lilyco42.top/oauth/authorize
  ?client_id=<client_id>
  &redirect_uri=<登记过的回调地址，需 URL 编码>
  &response_type=code
  &scope=openid profile email
  &state=<随机值，防 CSRF>
  &nonce=<随机值，可选>
  &code_challenge=<base64url(sha256(code_verifier))>
  &code_challenge_method=S256
```

`code_verifier` 是 32+ 字节随机串，只保存在你的后端/会话里。

## 3. 用授权码换令牌

`POST https://2fa.lilyco42.top/oauth/token`，`application/x-www-form-urlencoded`：

```
grant_type=authorization_code
&code=<回调里的 code>
&client_id=<client_id>
&client_secret=<client_secret>
&code_verifier=<原 code_verifier>
```

返回：

```json
{
  "access_token": "…",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "…",
  "scope": "openid profile",
  "id_token": "<JWT>"
}
```

授权码一次性、5 分钟有效。刷新：`grant_type=refresh_token&refresh_token=…&client_id=…&client_secret=…`。

## 4. 读取用户信息

`GET https://2fa.lilyco42.top/oauth/userinfo`，头部 `Authorization: Bearer <access_token>`：

```json
{ "sub": "lilyco", "preferred_username": "lilyco", "email": "lilyco@lilyco42.top" }
```

（`email` 只在授权了 `email` scope 时返回。）

## 5. 校验 ID Token

JWT 头 `{"alg":"EdDSA","typ":"JWT","kid":"k1"}`。用 `/oauth/jwks.json` 公钥（Ed25519）验签，并检查：
`iss == https://2fa.lilyco42.top`、`aud == client_id`、`exp` 未过期、`nonce` 与发起时一致。

## 注意

- 回调地址必须与登记的一致，否则授权端点直接 400。
- `redirect_uri` 可以是 http（本机开发）或 https，生产请用 https。
- 用户可随时在「账户对接 → 已授权的应用」撤销授权；撤销后已发出的令牌会在 1 小时内过期。
- 令牌、授权码存在 KV，access token 1 小时、refresh token 30 天。
