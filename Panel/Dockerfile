# ============================================================
# 基于官方 pterodactylchina/panel:v1.15.3.0 的自定义镜像
#
# 【严禁改回 latest】上游在 2026-12-11 把 latest 指向了 2.0.0.0（Laravel 13 大版本，
# 已移除 prologue/alerts）。1.15.x 的 config/app.php 仍要注册该 provider，
# 混用会直接导致 ProviderRepository 报“Class not found → 全站 502”。
# 升级时必须同时改这里和 workflow 里的源码分支，两边版本永远保持一致。
#
# 思路：官方镜像已含编译好的 1.15.3.0 运行时（PHP8.3 / nginx / supervisord /
#       entrypoint / 已编译前端），我们只需叠加编译后的前端资源
#       （模组包一键安装页 + 侧边栏改版）。
#   好处：不用每次重跑 composer / 装 PHP 扩展 / apk add，构建快、运行时与官方一致。
#   数据库相关保持官方默认，不做任何改动。
# ============================================================

# ---- 阶段 0：编译我们修改过的前端 ----
FROM node:22-alpine AS frontend
WORKDIR /app
# 全量拷贝源码（官方 panel 无 .dockerignore，新增前端组件目录会被完整带进编译）。
# 前端新增组件（如 dstmodmanager/）只需同步到 Eggs/Panel，webpack 自动打进 assets，
# 本阶段无需额外 COPY 行。
COPY . ./
RUN yarn install --frozen-lockfile \
    && yarn run build:production

# ---- 阶段 1：以官方镜像为底座，只叠加前端资源 ----
FROM pterodactylchina/panel:v1.15.3.0

# 修复 session.upload_progress 漏洞
COPY .github/docker/www.conf /usr/local/etc/php-fpm.d/www.conf

# 覆盖前端静态资源：整体复制 public/（编译产物 assets + 自定义静态目录 worldgen 等）。
# 之前只 COPY public/assets，不经 webpack 编译的 public/worldgen 图标会漏进不了镜像；
# 整体覆盖后 favicons/themes/worldgen 等静态目录自动跟随，无需逐目录加 COPY 行。
COPY --from=frontend /app/public ./public

# 覆盖后端 PHP 改动（模组包本地化接口 + egg 变量自动同步 + Steam 创意工坊代理 + 模组管理）：
# 官方镜像内置的是未含这些改动的旧代码，必须把改动的控制器/路由/config 覆盖进去，
# 否则运行时路由 /api/client/modpacks 会报 "route could not be found"。
# 目录级覆盖：Docker COPY 目录是"合并覆盖同名文件"——Eggs/Panel 新增的后端文件
# （新控制器/服务/路由）自动被 include，无需每次逐文件加 COPY 行。
# 基座锁定 v1.15.3.0（workflow clone 的分支），目录覆盖后与官方源码保持一致。
COPY app/ ./app/
COPY routes/ ./routes/
COPY config/ ./config/

# 覆盖容器启动脚本与 nginx 模板：
# 官方镜像内置的是官方旧版 entrypoint（含 certbot 调用），必须用我们修改后的版本替换，
# 否则启动时仍会调用已被卸载的 certbot 并报 "certbot: not found"，证书检查也不会执行。
COPY .github/docker/ ./.github/docker/

# 移除容器内 certbot（证书由宿主机宝塔签发并自动续期、映射进容器，容器内不再需要申请/续期）
# 同时清掉官方镜像内置的每天 23:00 certbot renew 定时任务
# 连接带自签/不受信证书的 MySQL 时跳过服务器证书校验
# （否则 schema 导入会报 "certificate is NOT trusted"）。
# 用 MariaDB 客户端认的 ssl-verify-server-cert=0；不能用 ssl-mode（MariaDB 不认，会报 unknown variable 中止）。
RUN apk del certbot certbot-nginx \
    && sed -i '/certbot/d' /var/spool/cron/crontabs/root \
    && mkdir -p /root && printf '[client]\nssl-verify-server-cert=0\n' > /root/.my.cnf \
    && mkdir -p /app/storage/modpacks/logos

# 清掉可能存在的路由/配置缓存，确保新路由与 config 改动生效（尽力而为，不阻断构建）
RUN php artisan optimize:clear || true

# 硬校验：底座 vendor 必须与 1.15.x 源码匹配。
# 只检查 autoload 能否解析 provider，不启动 Laravel（启动会连数据库，构建期无 DB 会失败）。
# 上游把 latest 指向 2.0.0.0 后会缺这个包，导致运行时 ProviderRepository Class not found / 全站 502。
RUN php -r "require '/app/vendor/autoload.php'; if (!class_exists('Prologue\\Alerts\\AlertsServiceProvider')) { fwrite(STDERR, 'FATAL: 底座缺少 prologue/alerts，底座版本与源码不匹配'.PHP_EOL); exit(1); } echo 'vendor check OK'.PHP_EOL;"
