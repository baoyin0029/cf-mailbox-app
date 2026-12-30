# CF Mailbox · 手机一键部署邮箱

一个单文件 Cloudflare Workers 邮箱服务：**别人打开网址即可注册邮箱、登录收信**。零 npm 依赖、自动建 D1 表、自动生成签名密钥，不用命令行、不用改配置文件。

## 一键部署

在手机浏览器打开：

```
https://deploy.workers.cloudflare.com/?url=https://github.com/baoyin0029/cf-mailbox
```

用 GitHub 登录授权 → 点「创建并部署」。Cloudflare 会自动创建 Worker、D1 数据库并绑定好，无需填写任何密钥。

若部署页面出现 `MAIL_DOMAIN` 输入框，填你的域名（例如 `example.com`，不要带 `@`）；如果没出现，部署后在 Worker →「设置」→「变量」里新增 `MAIL_DOMAIN` 即可。

## 部署后只需做一件事

进入 Cloudflare → 你的域名 → **Email / Email Routing** → 启用 → 添加 **Catch-all address** 规则 → 动作选 **Send to a Worker** → 选择刚部署的 Worker。

之后发给 `任意名字@你的域名` 的邮件，只有已注册的地址会被接收，未注册的直接拒收。

## 功能

- 自助注册邮箱（邮箱名 + 密码，PBKDF2 加盐哈希存储）
- 登录 / 退出，HttpOnly 签名 Cookie 会话
- 收件箱列表、邮件详情、15 秒自动刷新
- 收信只投递给已注册用户，避免垃圾邮件堆积
- 支持 UTF-8 中文主题（MIME 编码解码）、base64 / quoted-printable 正文

## 说明

- 仅支持**收信**（发信需另配 Resend 等第三方发件服务）
- 邮件正文上限 30000 字符，原始邮件上限 1 MB，以适配 Cloudflare 免费版 Email Worker 的 CPU 限制
- 密码无法找回，请提醒注册者妥善保存

## 文件

| 文件 | 作用 |
|---|---|
| `wrangler.jsonc` | Worker 与 D1 配置（不写 database_id，由部署按钮自动创建） |
| `src/index.js` | 全部后端逻辑与前端页面，单文件、零依赖 |
| `package.json` | 部署页面的域名变量说明 |
