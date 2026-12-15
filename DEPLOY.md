# 部署到 https://www.opentxt.cn

静态文件由 GitHub Actions 在推送到 `main` 时使用 Node.js 20 构建，再通过 EdgeOne CLI 直接上传 `public/` 到腾讯云国内站 EdgeOne Pages（Makers）项目 `opentxt-blog`。

- 站点：`https://www.opentxt.cn`（`_config.yml` 的 `url`；裸域 `https://opentxt.cn` 通过 Nginx 301 跳转）
- EdgeOne 项目：`opentxt-blog`（加速区 `global`，生产环境 `production`）
- 工作流：`.github/workflows/deploy-edgeone.yml`
- 触发：push 到 `main`，或手动 `workflow_dispatch`

## 本地开发

```bash
npm ci
npm run build    # hexo generate，输出到 public/（已被 gitignore）
npm run serve    # 本地预览，等同 npm run server
```

`public/` 和 `node_modules/` 不要提交。

## GitHub Actions 密钥

在仓库 Settings → Secrets and variables → Actions 中配置：

| Secret | 必填 | 含义 |
| --- | --- | --- |
| `EDGEONE_API_TOKEN` | 是 | 在腾讯云 EdgeOne Pages/Makers 控制台（国内站）生成的 API Token |

## CI 里的 Node

工作流使用 Node.js 20。Hexo 6.3 要求 Node `>=12.13.0`，内嵌主题 Stellar 1.27 在 Node 20 LTS 下验证通过。
