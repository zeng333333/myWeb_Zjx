# Hub - 多功能 Web 平台

纯后端 API 服务（Django + DRF），为微信小程序和 GitHub Pages 前端提供接口。

> 网页前端已迁出本仓库，独立托管在 GitHub Pages（`https://zeng333333.github.io/`）。
> 本仓库不再包含任何页面模板与静态前端，只保留 API、管理后台和上传文件服务。

## 快速开始

```bash
git clone https://github.com/cn333333/myWeb_Zjx.git web
cd web

# macOS 一键启动后端开发服务
chmod +x 启动服务.command
./启动服务.command
```

启动后访问：

| 服务 | 地址 |
| --- | --- |
| Django 后端 | http://localhost:8000/ |
| API 接口 | http://localhost:8000/api/ |
| Django 管理后台 | http://localhost:8000/admin |

## 服务模块

| 模块 | 路径前缀 | 应用 | 说明 |
| --- | --- | --- | --- |
| API 接口 | `/api/` | DRF | RESTful API（认证 / 仓库 / 打卡同步） |
| 管理后台 | `/admin/` | Django Admin | 数据管理（建议配 IP 白名单） |
| 上传文件 | `/media/` | Django MEDIA_ROOT | 工具文件下载 |
| 根路径 | `/` | Nginx | 返回一行纯文本 `API Service` |

## 架构总览

```
┌──────────────────────────┐   ┌──────────────────────────┐
│  微信小程序（打卡助手）   │   │  GitHub Pages 前端        │
│  不涉及 CORS             │   │  zeng333333.github.io     │
└────────────┬─────────────┘   └────────────┬─────────────┘
             │                              │ 跨域需 CORS
             └──────────────┬───────────────┘
                            ▼
┌─────────────────────────────────────────────────────────┐
│  后端层 — Django + DRF + SimpleJWT                      │
│  /hub/                                                  │
│  ├── hub/settings.py    CORS / DRF / JWT 配置            │
│  ├── hub/auth_*.py      认证模块（登录/注册/Token刷新）  │
│  ├── store/api/         仓库模块 API                     │
│  └── checkin/           打卡云同步 API（含数据空间）     │
└──────────────────────────┬──────────────────────────────┘
                           │ Gunicorn / runserver
                           ▼
┌─────────────────────────────────────────────────────────┐
│  部署层 — Nginx 反向代理                                │
│  根路径    /        → 纯文本 "API Service"              │
│  API 转发  /api/    → Django (127.0.0.1:8000)           │
│  媒体文件  /media/  → Django MEDIA_ROOT                 │
│  管理后台  /admin/  → Django Admin（可配 IP 白名单）     │
└─────────────────────────────────────────────────────────┘
```

## 项目结构

```
web/
├── hub/                         # Django 后端项目
│   ├── manage.py
│   ├── db.sqlite3               # SQLite 数据库文件
│   ├── hub/                     # 项目配置
│   │   ├── settings.py          # Django + DRF + JWT + CORS 配置
│   │   ├── urls.py              # 根路由（含 /api/ 入口）
│   │   ├── api_urls.py          # API 路由聚合
│   │   ├── auth_views.py        # 登录/注册视图
│   │   ├── auth_serializers.py
│   │   └── auth_urls.py
│   ├── store/                   # 应用仓库模块（仅保留 API）
│   │   ├── models.py
│   │   └── api/                 # REST API（serializers/views/urls）
│   ├── checkin/                 # 打卡云同步模块（快照 / 数据空间）
│   ├── static/                  # 收集的静态文件（仅 Admin 使用）
│   └── media/                   # 用户上传文件
├── nginx/                       # Nginx 配置
│   └── conf/nginx.conf          # 本地开发用 Nginx 配置（端口 8080）
├── requirements.txt             # Python 依赖
├── deploy_bt.sh                 # 宝塔面板生产部署脚本（交互式）
├── update.sh                    # 代码更新脚本（非交互式）
└── 启动服务.command              # macOS 双击启动开发环境
```

## 功能说明

本仓库只提供接口，不再包含任何页面：

- **应用仓库 API**：工具列表 / 详情 / 上传 / 下载（含下载次数统计）
- **打卡云同步 API**：快照存取、版本冲突检测、数据空间（多微信号共用）
- **管理后台**：Django Admin 查看与维护上述数据

页面渲染全部由外部前端负责：微信小程序 + GitHub Pages。

## API 接口总览

### 认证

| API 路径 | 方法 | 说明 | 认证 |
| --- | --- | --- | --- |
| `/api/auth/login/` | POST | 用户登录 | 公开 |
| `/api/auth/refresh/` | POST | Token 刷新 | 需 refresh_token |

### 应用仓库

| API 路径 | 方法 | 说明 | 认证 |
| --- | --- | --- | --- |
| `/api/store/tools/` | GET | 工具列表 | 公开 |
| `/api/store/tools/` | POST | 上传工具 | 管理员 |
| `/api/store/tools/<id>/` | GET | 工具详情 | 公开 |
| `/api/store/tools/<id>/` | DELETE | 删除工具 | 管理员 |
| `/api/store/tools/<id>/download/` | GET | 工具下载 | 公开 |

### 打卡云同步（checkin）

小程序端把本地数据整包推送到服务端，服务端按版本号存取、防覆盖；服务端不解析业务字段。

| API 路径 | 方法 | 说明 | 认证 |
| --- | --- | --- | --- |
| `/api/checkin/login/` | POST | code 换 openid 并签发 token（7 天） | 公开 |
| `/api/checkin/sync/pull/` | GET | 拉取当前用户全量快照 | 需 token |
| `/api/checkin/sync/push/` | POST | 整包覆盖上传（带 baseVersion，冲突返回 409） | 需 token |
| `/api/checkin/space/` | GET | 查询当前用户所在数据空间（spaceId / memberCount / isOwner） | 需 token |
| `/api/checkin/space/code/` | POST | 生成一次性绑定码（6 位数字，10 分钟有效，同空间重复生成旧码作废） | 需 token |
| `/api/checkin/space/join/` | POST | 凭绑定码加入空间（只改 openid→space 映射，不动快照） | 需 token |
| `/api/checkin/space/leave/` | POST | 退出空间（新建单人空间并复制当前快照，退出不丢数据） | 需 token |

> V2 起数据归属从 openid 提升为 space_id：两个微信号加入同一空间即共用一份快照；V1 客户端不受影响。
> 需在运行环境配置 `WX_APPID` / `WX_SECRET` 环境变量；小程序 request 域名上线前需 HTTPS + 已备案域名。

## 跨域（CORS）

前端在 GitHub Pages，与 API 域名不同源，因此需要白名单：

```python
CORS_ALLOWED_ORIGINS = [
    'https://zeng333333.github.io',
    'http://localhost:5173',
]
CORS_ALLOW_CREDENTIALS = True
CORS_EXPOSE_HEADERS = ['Content-Disposition']   # 下载文件名跨域可见
```

- 微信小程序不走浏览器同源策略，**不受 CORS 影响**
- 新增前端域名（如自定义域名）时必须加到 `CORS_ALLOWED_ORIGINS`，**不能写 `*`**
- 前端请求需带 `Authorization: Bearer <token>`，预检 OPTIONS 由 `corsheaders` 自动处理

## 技术栈

### 后端

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| Django | 4.2 | Web 框架 |
| Django REST Framework | 3.16 | RESTful API |
| djangorestframework-simplejwt | 5.5 | JWT 认证（Access 2h / Refresh 7d） |
| django-cors-headers | 4.9 | 跨域支持 |
| PyMySQL | 1.1 | MySQL 驱动（生产可选） |
| Gunicorn | - | 生产 WSGI 服务器 |
| SQLite | - | 默认数据库 |

### 前端（不在本仓库）

| 端 | 位置 | 说明 |
| --- | --- | --- |
| 微信小程序 | 独立小程序项目 | 通过 `/api/checkin/` 云同步 |
| 网页 | `https://zeng333333.github.io/` | 通过 `/api/` 访问，需 CORS |

### 部署

- Nginx — 反向代理 + 静态资源服务
- systemd — Gunicorn 进程守护（生产）
- 宝塔面板 — 可选的服务器管理面板

## 本地部署

### macOS 开发环境

```bash
git clone https://github.com/cn33331/myWeb_Zjx.git web
cd web

# 一键启动后端开发服务
chmod +x 启动服务.command
./启动服务.command
```

> 本仓库不含前端，本地只起 Django（8000 端口）。调试网页前端时，在 GitHub Pages 项目里把 `BASE_URL` 指向 `http://localhost:8000`，并把该来源加入 `CORS_ALLOWED_ORIGINS`。

### Linux 生产环境（宝塔面板）

#### 连接服务器（阿里云 Workbench CLI）

阿里云 ECS 可通过 Workbench CLI 免公网 IP 登录，本机已安装 `/usr/local/bin/workbench`：

```bash
# 交互式登录（等价于 ssh root@<IP>）
workbench connect -i i-wz90edkrcaxl5ld0lg8n -r cn-shenzhen

# 非交互执行单条命令（适合脚本化运维）
workbench exec -i i-wz90edkrcaxl5ld0lg8n -r cn-shenzhen -c "systemctl status hub --no-pager"

# 上传 / 下载文件（迁移数据时用）
workbench upload   -i i-wz90edkrcaxl5ld0lg8n -r cn-shenzhen --local ./file --remote /www/wwwroot/zjx/
workbench download -i i-wz90edkrcaxl5ld0lg8n -r cn-shenzhen --remote /www/wwwroot/zjx/hub/db.sqlite3 --local ./db.sqlite3
```

> 每次 `exec` 都是独立 shell，`cd` / `export` 不保留，需要用 `&&` 串联。
> 腾讯云等其它厂商的机器仍用普通 `ssh root@<IP>`。

#### 部署

```bash
cd /www/wwwroot
git clone https://github.com/cn33331/myWeb_Zjx.git zjx
cd zjx

# 交互式部署（自动创建虚拟环境、安装依赖、迁移数据库、生成 Nginx 配置）
chmod +x deploy_bt.sh
./deploy_bt.sh
```

> 项目建议放在 `/www/wwwroot/`。虽然现在不再提供静态页面，但 Admin 的静态资源仍由 Nginx 以 `www` 用户读取，放在 `/root` 下会遇到权限问题。

`deploy_bt.sh` 会交互式引导完成以下步骤：

1. 检测 Python 环境
2. 创建虚拟环境并安装 Python 依赖 + Gunicorn
3. 执行数据库迁移与静态文件收集
4. 检查/创建管理员账号
5. 生成 Nginx 配置（含 Admin IP 白名单设置，检测到证书时自动启用 443）

部署完成后，按脚本提示配置 Gunicorn 守护进程：

```bash
# 方式一：systemd
cat > /etc/systemd/system/hub.service << 'EOF'
[Unit]
Description=Hub Platform Gunicorn Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/www/wwwroot/zjx/hub
ExecStart=/www/wwwroot/zjx/venv/bin/gunicorn hub.wsgi:application --bind 127.0.0.1:8000 --workers 4
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl start hub
systemctl enable hub

# 方式二：宝塔面板 Supervisor 插件
# 启动命令: /www/wwwroot/zjx/venv/bin/gunicorn hub.wsgi:application --bind 127.0.0.1:8000 --workers 4
# 启动目录: /www/wwwroot/zjx/hub

# 重载 Nginx
/www/server/nginx/sbin/nginx -t && /www/server/nginx/sbin/nginx -s reload
```

启动后访问：`http://服务器公网IP/`

### 代码更新流程

```bash
cd /www/wwwroot/zjx

# 一键更新（拉取代码、检查依赖、迁移数据库、重启服务）
chmod +x update.sh
./update.sh
```

`update.sh` 只负责**代码层面**的更新：拉代码 → 装依赖 → 迁移 → 收集静态文件 → 重启 `hub` 服务。前端在 GitHub Pages，更新前端只需推它自己的仓库。

它**不会重建 Nginx 配置**。以下情况需要额外执行一次 `--nginx-only`：

- 修改了域名 / 服务器公网IP
- 新增或更换 SSL 证书
- 调整了 Admin IP 白名单
- 首次配置 HTTPS

```bash
cd /www/wwwroot/zjx
./deploy_bt.sh --nginx-only
```

该模式会跳过依赖安装和数据库迁移，只重建 Nginx 配置并重载，几秒完成。

| 脚本 | 用途 | 模式 |
| --- | --- | --- |
| `deploy_bt.sh` | 首次部署 | 交互式 |
| `deploy_bt.sh --nginx-only` | 仅重建 Nginx 配置并重载 | 交互式 |
| `update.sh` | 日常更新 | 非交互式 |

更新后的验证：

```bash
# 服务状态
systemctl status hub --no-pager | head -10

# 根路径（期望 200，正文为 API Service）
curl -I 'https://你的域名/'

# 后端链路（期望 401，不是 502/404/500）
curl -I 'https://你的域名/api/checkin/sync/pull/'
```

失败时按顺序看三处日志：

```bash
journalctl -u hub -n 60 --no-pager        # Django 异常栈 / Gunicorn 启动错误
tail -30 /www/wwwlogs/hub_error.log       # Nginx 层（反代、权限、路径）
tail -50 /www/wwwroot/zjx/hub/logs/checkin.log   # 业务日志（小程序联调）
```

### SSL 证书配置（HTTPS）

微信小程序要求 `request` 域名必须为 HTTPS（TLS 1.2+、443 端口、不能带端口号），因此生产环境必须配置证书。

证书统一用 **acme.sh + Let's Encrypt** 自动签发与续期，不再依赖云厂商的免费 DV 证书（90 天到期、需手动重签）。

**① 放行 443 端口**

云厂商控制台 → 安全组 → 入方向规则添加 `443/TCP`。仅开服务器本地防火墙不够，安全组不放行时外部依然无法连接。

同时确认域名已解析到本机：`dig +short www.example.com` 必须返回服务器公网 IP，否则 ACME 验证必然失败。

**② 安装 acme.sh**

```bash
# 官方脚本走 raw.githubusercontent.com，国内机器常被拦截，改用 git clone
git clone --depth 1 https://github.com/acmesh-official/acme.sh.git /tmp/acme_src \
  || git clone --depth 1 https://gitee.com/neilpang/acme.sh.git /tmp/acme_src

cd /tmp/acme_src && ./acme.sh --install --nocron
/root/.acme.sh/acme.sh --version
```

> 加 `--nocron` 是有意为之：续期任务统一写到 `/etc/cron.d/`，避免与宝塔面板管理的 root crontab 互相覆盖。

**③ 准备 ACME 验证目录**

`HTTP-01` 验证需要网站根目录下能访问到 `/.well-known/acme-challenge/` 下的临时文件：

```bash
mkdir -p /www/wwwroot/acme-webroot/.well-known/acme-challenge
chmod -R 755 /www/wwwroot/acme-webroot
```

对应 Nginx 片段已内置在 `deploy_bt.sh` 生成配置的模板中，**不要删除**：

```nginx
location ^~ /.well-known/acme-challenge/ {
    default_type text/plain;
    root /www/wwwroot/acme-webroot;
}
```

自检（期望输出 200）：

```bash
echo ok > /www/wwwroot/acme-webroot/.well-known/acme-challenge/probe
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/.well-known/acme-challenge/probe
rm -f /www/wwwroot/acme-webroot/.well-known/acme-challenge/probe
```

**④ 签发并部署证书**

`-d` 可重复，第一个为主域名；显式指定 `--server letsencrypt` 是为了绕开 acme.sh 默认 CA（ZeroSSL）强制要求注册邮箱：

```bash
/root/.acme.sh/acme.sh --issue \
  -d www.example.com -d example.com \
  --webroot /www/wwwroot/acme-webroot \
  --server letsencrypt \
  --keylength 2048
```

签发成功后 `/root/.acme.sh/<域名>/` 下会生成 `fullchain.cer`、`<域名>.key`。随后把证书安装到项目约定的 `CERT_DIR`，换证后自动 reload Nginx：

```bash
/root/.acme.sh/acme.sh --install-cert -d www.example.com \
  --key-file       /www/server/panel/vhost/cert/hub/privkey.pem \
  --fullchain-file /www/server/panel/vhost/cert/hub/fullchain.pem \
  --reloadcmd      "nginx -t && nginx -s reload"

chmod 644 /www/server/panel/vhost/cert/hub/fullchain.pem
chmod 600 /www/server/panel/vhost/cert/hub/privkey.pem
```

> `--install-cert` 会把这组路径记录进 `/root/.acme.sh/<域名>/<域名>.conf`，以后每次续期都自动写回同一位置，无需重复指定。
>
> **证书文件严禁提交到 git**，私钥一旦入库即视为泄露。它们以未跟踪文件形式存在于服务器，`update.sh` 的 `git reset --hard` 不会删除。

**⑤ 配置自动续期**

```bash
cat > /etc/cron.d/acme-renew <<'EOF'
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
17 3 * * * root /root/.acme.sh/acme.sh --cron --home /root/.acme.sh > /dev/null 2>&1
EOF
chmod 644 /etc/cron.d/acme-renew
```

验证续期任务可正常执行（未被续期时输出 `Skipping`，属正常）：

```bash
/root/.acme.sh/acme.sh --cron 2>&1 | tail -5
```

**⑥ 重建 Nginx 配置并验证**

```bash
cd /www/wwwroot/zjx
./update.sh                      # 拉取最新代码
./deploy_bt.sh --nginx-only      # 重建配置并自动重载
```

脚本会自动检测 `CERT_DIR`（默认 `/www/server/panel/vhost/cert/hub`）下的 `fullchain.pem` 与 `privkey.pem`：

- 存在 → 生成 `listen 443 ssl` 配置，输出「检测到 SSL 证书，将同时启用 443 端口」
- 不存在 → 仅生成 HTTP 配置并给出提示，站点仍可正常访问

交互提示按如下填写：

```
请输入服务器公网IP: <公网IP>
请输入站点域名(可选): www.example.com example.com   # 多个域名用空格分隔
请输入允许访问 Admin 的 IP 地址: <你的公网IP>
```

验证：

```bash
# 证书主体与有效期
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 证书链完整性：每个 depth 都应出现 verify return:1，且无 verify error
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>&1 \
  | grep -E 'depth=|verify'

# 页面可访问
curl -I https://www.example.com/

# 后端链路（无 token 应返回 401 而非 502/404）
curl -I https://www.example.com/api/checkin/sync/pull/
```

> 微信小程序生产环境会校验**完整证书链**，只部署站点证书（缺中间 CA）会导致小程序请求失败而开发者工具正常。acme.sh 生成的 `fullchain.cer` 已含中间证书，`--fullchain-file` 参数保证写到位；用上面第二条命令确认 `depth` 至少到 1。

## 关键配置

| 配置项 | 值 | 说明 |
| --- | --- | --- |
| `DEBUG` | `False` | 生产环境已关闭调试模式 |
| `JWT Access Token` | 2 小时 | 访问令牌有效期 |
| `JWT Refresh Token` | 7 天 | 刷新令牌有效期 |
| `DATA_UPLOAD_MAX_MEMORY_SIZE` | 500 MB | 请求数据上传上限 |
| `FILE_UPLOAD_MAX_MEMORY_SIZE` | 25 MB | 文件上传内存阈值 |
| `Nginx client_max_body_size` | 500 MB | Nginx 请求体大小限制 |
| `CORS_ALLOWED_ORIGINS` | zeng333333.github.io, localhost:5173 | 允许的跨域前端来源 |
| `CORS_EXPOSE_HEADERS` | Content-Disposition | 跨域下载时暴露文件名 |
| `PAGE_SIZE` | 10 | DRF 分页大小 |

## 安全注意事项

1. 生产环境确保 `DEBUG = False`（当前已配置）
2. `CORS_ALLOWED_ORIGINS` 仅允许前端域名，不要使用通配符
3. `SECRET_KEY` 应通过环境变量管理，不要硬编码在代码中
4. 仅开放 80/443 端口，限制 8000 端口仅本地访问
5. 利用 `deploy_bt.sh` 的 Admin IP 白名单功能限制 `/admin/` 访问
6. 部署 SSL 证书（Let's Encrypt）强制 HTTPS

## License

详见 [LICENSE](LICENSE)。
