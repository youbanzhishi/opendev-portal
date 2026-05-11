# OpenDev Portal 部署文档

## 项目基本信息

| 项目 | 值 |
|------|------|
| 框架 | Astro 5.x 静态站点 |
| 构建命令 | `npm run build`（内部执行 `astro check && astro build`） |
| 输出目录 | `dist/` |
| Node 要求 | ≥ 18.14.1 |
| 站点地址 | https://opendev.dev |
| 页面 | 首页 `/`、`/daw`、`/link`、`/vault` |
| 特殊文件 | `/.well-known/agent.json`（智能体发现协议） |

## 环境变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `SITE` | 站点完整URL，Astro用于生成sitemap和canonical | `https://opendev.dev` |

> ⚠️ `SITE` 已在 `astro.config.mjs` 中硬编码为 `https://opendev.dev`，如需覆盖可通过环境变量设置：`SITE=https://opendev.dev npm run build`

---

## 部署方式一：GitHub Pages

### 1. 启用 GitHub Pages

1. 进入仓库 **Settings → Pages**
2. Source 选择 **GitHub Actions**
3. 保存

### 2. 创建 GitHub Actions 工作流

在仓库中创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

> ⚠️ 推送到 `main` 分支后自动触发部署，也可在 Actions 页面手动触发

### 3. 自定义域名绑定

**3a. 添加 CNAME 文件**

在 `public/` 目录下创建 `CNAME` 文件（构建时自动复制到 `dist/`）：

```bash
echo "opendev.dev" > public/CNAME
```

**3b. DNS 配置**

在你的域名 DNS 管理商添加：

| 类型 | 名称 | 值 |
|------|------|------|
| CNAME | `@` | `youbanzhishi.github.io` |

> ⚠️ DNS 生效需要几分钟到几小时，可用 `dig opendev.dev` 验证

**3c. GitHub 侧配置**

Settings → Pages → Custom domain → 填入 `opendev.dev` → Save

勾选 **Enforce HTTPS**

### 4. HTTPS

GitHub Pages 自动提供 HTTPS 证书，勾选 **Enforce HTTPS** 即可。自定义域名绑定后证书自动签发，可能需要等待几分钟。

---

## 部署方式二：Cloudflare Pages

### 1. 连接 GitHub 仓库

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → Workers & Pages → Create → Pages
2. 选择 **Connect to Git**
3. 授权 GitHub 并选择 `youbanzhishi/opendev-portal` 仓库
4. 配置构建参数：

| 配置项 | 值 |
|--------|------|
| Production branch | `main` |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Node.js version | `20`（环境变量 `NODE_VERSION=20`） |

5. 点击 **Save and Deploy**

### 2. 自定义域名绑定

1. Cloudflare Dashboard → 你的 Pages 项目 → Custom domains → Add
2. 输入 `opendev.dev`
3. Cloudflare 自动添加 DNS 记录：

| 类型 | 名称 | 值 |
|------|------|------|
| CNAME | `opendev.dev` | `opendev-portal.pages.dev` |

> ⚠️ 如果域名不在 Cloudflare 托管，需手动到域名 DNS 管理商添加上述 CNAME 记录

### 3. Cloudflare Pages 优势

- ✅ 全球 CDN（300+ 节点）
- ✅ 自动 SSL（Universal SSL）
- ✅ 无限带宽
- ✅ 每次 push 自动预览部署（Preview Deployments）
- ✅ 自动 Brotli/Gzip 压缩

---

## 部署方式三：自建服务器（Nginx）

### 1. 本地构建

```bash
# 克隆仓库
git clone https://github.com/youbanzhishi/opendev-portal.git
cd opendev-portal

# 安装依赖并构建
npm install
npm run build

# 构建产物在 dist/ 目录，将其上传到服务器
# scp -r dist/* user@your-server:/var/www/opendev/
```

### 2. Nginx 配置

创建 `/etc/nginx/sites-available/opendev.dev`：

```nginx
server {
    listen 80;
    server_name opendev.dev www.opendev.dev;
    root /var/www/opendev;
    index index.html;

    # SPA fallback — 所有路径回退到 index.html
    location / {
        try_files $uri $uri/ $uri.html /index.html;
    }

    # .well-known 必须直接返回文件
    location /.well-known/ {
        try_files $uri =404;
    }

    # 静态资源长缓存（Astro 构建产物带 hash）
    location /_astro/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # HTML 文件不缓存，确保更新及时
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml image/svg+xml;
    gzip_min_length 256;
    gzip_comp_level 6;

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

启用站点：

```bash
sudo ln -s /etc/nginx/sites-available/opendev.dev /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 3. systemd Service（可选，用于 astro preview）

如果不想用 Nginx 而想用 Astro 内置预览服务器：

创建 `/etc/systemd/system/opendev-portal.service`：

```ini
[Unit]
Description=OpenDev Portal (Astro Preview)
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/opendev-portal
ExecStart=/usr/bin/node node_modules/.bin/astro preview --host 0.0.0.0 --port 4321
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now opendev-portal
```

> ⚠️ `astro preview` 不是生产级服务器，推荐仅用于预览。生产环境请用 Nginx 托管 `dist/` 静态文件。

### 4. Let's Encrypt SSL

```bash
# 安装 certbot
sudo apt install certbot python3-certbot-nginx -y

# 签发证书并自动配置 Nginx
sudo certbot --nginx -d opendev.dev -d www.opendev.dev

# 验证自动续期
sudo certbot renew --dry-run
```

> ⚠️ 确保域名 DNS 已指向服务器 IP，且 80/443 端口开放

---

## 构建验证：部署后检查清单

部署完成后，逐项验证：

| # | 检查项 | 验证命令/方法 | 预期结果 |
|---|--------|---------------|----------|
| 1 | 首页可访问 | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/` | `200` |
| 2 | DAW 页面 | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/daw` | `200` |
| 3 | Link 页面 | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/link` | `200` |
| 4 | Vault 页面 | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/vault` | `200` |
| 5 | agent.json | `curl -s https://opendev.dev/.well-known/agent.json \| head -5` | 返回 JSON，含 `schema_version` 字段 |
| 6 | 移动端适配 | 手机浏览器访问首页 | 布局正常、无横向滚动 |
| 7 | SEO 标签 | `curl -s https://opendev.dev/ \| grep -o '<title>[^<]*</title>'` | 返回页面标题 |
| 8 | OG 图片 | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/og-image.png` | `200` |
| 9 | HTTPS | 浏览器访问 HTTP 自动跳转 HTTPS | ✅ |
| 10 | favicon | `curl -s -o /dev/null -w "%{http_code}" https://opendev.dev/favicon.svg` | `200` |

一键验证脚本：

```bash
#!/bin/bash
BASE="https://opendev.dev"
echo "=== OpenDev Portal 部署验证 ==="
for path in "/" "/daw" "/link" "/vault" "/.well-known/agent.json" "/favicon.svg" "/og-image.png"; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "${BASE}${path}")
  status="✅"
  [ "$code" != "200" ] && status="❌"
  echo "$status ${path} → HTTP $code"
done
title=$(curl -s "${BASE}/" | grep -o '<title>[^<]*</title>')
echo "SEO: $title"
```

---

## 故障排查

### 404 页面找不到

| 原因 | 解决方法 |
|------|----------|
| Nginx 未配置 SPA fallback | 检查 `try_files` 配置，确保有 `/index.html` 回退 |
| GitHub Pages 未生效 | 检查 Settings → Pages 是否已启用，Actions 是否成功 |
| 构建产物未上传 | 确认 `dist/` 目录存在且包含 `index.html` |
| CNAME 文件缺失 | 确认 `public/CNAME` 存在，内容为 `opendev.dev` |

### 构建失败

| 现象 | 解决方法 |
|------|----------|
| `astro check` 报错 | 本地运行 `npm run build` 查看具体错误，修复后重试 |
| `npm install` 失败 | 删除 `node_modules` 和 `package-lock.json`，重新 `npm install` |
| Node 版本不兼容 | 确认 Node ≥ 18.14.1，推荐 20.x LTS |
| 内存不足 | 增大 swap 或使用更大规格的 CI runner |

### 域名未生效

| 原因 | 解决方法 |
|------|----------|
| DNS 未配置/未生效 | `dig opendev.dev` 检查解析结果，CNAME 应指向目标 |
| DNS 缓存 | 等待 TTL 过期（通常几分钟到几小时），或本地 `sudo systemd-resolve --flush-caches` |
| GitHub Pages 未绑定域名 | Settings → Pages → Custom domain → 确认已填入 |
| Cloudflare 代理模式问题 | DNS 记录确认代理状态（橙色云朵=代理，灰色=仅DNS） |
| SSL 证书未签发 | 等待几分钟自动签发；GitHub Pages 手动勾选 Enforce HTTPS |

### 其他常见问题

**Q: 推送代码后 GitHub Actions 没有触发？**
- 确认工作流文件在 `main` 分支的 `.github/workflows/` 目录下
- 检查 `on.push.branches` 是否包含 `main`

**Q: Cloudflare Pages 构建超时？**
- 检查 Build command 是否正确：`npm run build`
- 确认 `NODE_VERSION` 环境变量设为 `20`

**Q: /.well-known/agent.json 返回 404？**
- 确认 `public/.well-known/agent.json` 文件存在
- 检查 Nginx 配置中 `location /.well-known/` 的 `try_files`
- GitHub Pages / Cloudflare Pages 会自动托管 `public/` 下的文件
