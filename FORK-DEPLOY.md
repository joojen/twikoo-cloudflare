# Fork 部署说明（本仓库本地新增）

本仓库是 [twikoojs/twikoo](https://github.com/twikoojs/twikoo) 的 fork，用于把官方 **Twikoo 2.0** 的 Cloudflare Workers 适配器（`packages/server-cloudflare`）自动部署到 Cloudflare。

## 部署内容

- Worker：`twikoo-cloudflare`（地址 `https://twikoo-cloudflare.joojen-account.workers.dev`）
- 数据库：Cloudflare D1 `twikoo`（复用 1.x 既有数据，2.0 自动补 `extra` 列、建 `cap_kv` 表）
- 前端 `envId` 填上面的 Worker 地址（含 `https://`），**地址未变，无需修改前端**

## 自动部署

`.github/workflows/deploy-cloudflare.yml` 在 push 到 `main` 或手动触发时：

1. 用 `.nvmrc` 的 Node 26 与 pnpm 安装依赖
2. 确保 D1 数据库存在并注入 id
3. 应用 `packages/server-cloudflare/schema.sql`
4. `pnpm -r --filter '@twikoojs/cloudflare...' build` 构建适配器及 workspace 依赖
5. 从 `packages/server-cloudflare` 部署 Worker

Secrets：`CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`。

## 同步官方更新

本仓库是官方 fork，可直接用 GitHub 网页的 **Sync fork** 按钮，或命令行：

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

合并官方更新后，push 会自动重新部署。若官方改动了 `deploy-cloudflare.yml` 或 `packages/server-cloudflare/wrangler.toml` 之外的文件，同步不会产生冲突；这两个文件是本 fork 的部署定制。

## 从 1.x 迁移说明

- 旧仓库已重命名为 `joojen/twikoo-cloudflare-legacy`（保留作回滚）。
- 1.x 的 D1 表结构与 2.0 对齐，评论/配置/计数数据原样保留。
- 2.0 变化：图片上传改用 S3 兼容图床（R2 走 S3 协议），直连 SMTP 不可用、邮件请用 SendGrid/MailChannels/Resend 的 HTTP 通道，新增 AI 垃圾评论检测。
