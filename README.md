# 张柯 · 个人作品集

> 四川传媒学院 · 2026 级计算机科学与技术 · 学号 2026316010072

一个用 HTML、CSS 与原生 JavaScript 完成的响应式个人作品集网站，也是《开发工具与工程实践》期末作品。网站从需求规划、界面开发到 Git 版本管理与 Linux 服务器部署，完整走通了一个小型 Web 项目从想法到上线的流程。

## 项目简介

网站以“把想法，做成能运行的作品”为主线，采用深色科技感与明亮留白交替的版式，集中展示个人信息、技术能力、代表作品和联系方式。

主要板块：

- **首屏 Hero**：张柯的个人介绍、专业身份与终端风格档案卡片。
- **关于我**：个人简介，以及学校、专业、关注方向三张信息卡。
- **技能**：前端开发、Git 与 GitHub、Vue 与前端工程、后端与数据库、游戏与创意编程、AI 辅助开发。
- **代表作品**：个人独立游戏 NeonDrift · 霓虹狂飙、四人小组课程项目校园报修平台、本作品集网站。
- **经历与兴趣**：成长时间线、课程项目实践与课堂之外的兴趣。
- **联系我**：邮箱、GitHub 仓库与学生身份信息。

### 主要特色

- 桌面端、平板端与手机端响应式布局，无横向滚动。
- 固定导航、移动端折叠菜单、滚动显现、当前章节高亮和回到顶部按钮。
- 原生 HTML / CSS / JavaScript 实现，**零第三方运行时依赖**，断网时直接打开首页也能完整显示。
- 语义化结构、键盘焦点样式、图片替代文本和 `prefers-reduced-motion` 支持。
- 统一 CSS 变量管理配色、圆角、阴影与字体，便于长期维护。
- 首页内置 v1.1.0 更新提示，用于展示“本地修改 → 提交推送 → 服务器更新 → 刷新生效”的完整发布流程。

## 技术栈

| 分类 | 技术 |
| :--- | :--- |
| 页面结构 | HTML5（语义化标签、ARIA 属性） |
| 样式与动效 | CSS3（自定义属性、Grid、Flexbox、过渡与关键帧动画） |
| 交互 | 原生 JavaScript（ES5+ 语法，无框架、无构建步骤） |
| 图标与图片 | 自绘 SVG、PNG |
| 版本管理 | Git、GitHub |
| 部署 | 腾讯云轻量应用服务器（Ubuntu 24.04 LTS）、Nginx 1.24.0、Git |

## 目录结构

```text
my-website/
├── index.html              # 网站首页（单页作品集）
├── css/
│   └── style.css           # 全站样式：设计变量、布局、动效、响应式
├── js/
│   └── main.js             # 交互：导航、滚动显现、章节高亮、回到顶部
├── assets/
│   ├── favicon.svg         # 网站图标（自绘 SVG）
│   └── neon-drift.png      # NeonDrift 游戏预览图
├── website-plan.md         # 网站规划：板块、结构图、风格配色与 AI 提示词
├── .gitignore
└── README.md               # 项目说明
```

## 本地运行

项目无需安装依赖，也无需编译。

### 方式一：直接打开

双击 `index.html`，或将其拖入浏览器，即可查看完整网站。

### 方式二：本地静态服务器（可选）

如果你希望用 `http://localhost` 方式预览，可在项目目录执行：

```bash
# 任选其一
python -m http.server 8080
# 或
npx serve .
```

然后访问 `http://localhost:8080`。

## 访问地址

本项目最终部署在腾讯云轻量应用服务器（成都地域，Ubuntu 24.04 LTS，Nginx）上：

**http://162.14.122.14/**

服务器配置为 2 核 CPU、2 GiB 内存、3 Mbps 带宽、40 GiB 系统盘，使用腾讯云个人认证新用户免费试用实例完成课程部署演示。

## 部署说明

以下为通用的 Linux 云服务器（Ubuntu / Debian）部署步骤。实际部署时请将安全组入方向放行 TCP 22 与 80 端口，并使用你自己的域名或公网 IP。

### 1. 准备服务器环境

```bash
sudo apt update
sudo apt install -y nginx git
nginx -v
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

### 2. 获取网站代码

```bash
sudo mkdir -p /var/www/my-website
sudo chown -R "$USER":"$USER" /var/www/my-website
git clone https://github.com/Zikng-2534156636/my-website.git /var/www/my-website
```

### 3. 配置 Nginx

新建站点配置 `/etc/nginx/sites-available/my-website`：

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/my-website;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(png|jpg|jpeg|svg|ico)$ {
        expires 7d;
        access_log off;
    }
}
```

启用站点并重新加载：

```bash
sudo ln -sf /etc/nginx/sites-available/my-website /etc/nginx/sites-enabled/my-website
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### 4. 浏览器验证

在浏览器中打开 `http://服务器公网IP/`，检查首页、作品图片、导航锚点及手机端布局。也可以先在服务器上自测：

```bash
curl -I http://127.0.0.1/
```

看到 `HTTP/1.1 200 OK` 即表示 Nginx 已能正常返回网站首页。

### 5. 后续更新流程

```bash
# 本地：修改并提交
git add .
git commit -m "feat: describe your change"
git push origin main

# 服务器：拉取并验证
cd /var/www/my-website
git pull --ff-only origin main
curl -I http://127.0.0.1/
```

随后刷新浏览器即可看到最新内容；Nginx 直接托管静态文件，无需重启服务。

> 说明：仅对图片设置 7 天缓存，CSS 与 JavaScript 保持默认校验策略，确保发布新版本后普通刷新即可及时加载新样式与脚本。

## 设计与实现说明

- **视觉**：以 `#0A1020`、`#080D19` 为深色底，`#2563EB` 品牌蓝与 `#22D3EE` 霓虹青作为强调色；浅色区域使用白色与 `#F5F7FB` 形成阅读节奏。
- **首屏**：大号姓名配合终端卡片，代码中的 `school`、`major`、`focus`、`status` 与个人真实信息对应。
- **作品展示**：NeonDrift 使用真实游戏截图作为主推项目，另外两个项目采用 CSS 绘制的界面示意图，减少不必要的图片体积。
- **响应式**：设置 1120 px、980 px、760 px、480 px 四个断点；小屏下导航折叠、卡片单列、按钮铺满宽度。
- **渐进增强**：未启用 JavaScript 时内容仍完整可读；启用后增加滚动显现和滚动监听。用户开启“减少动态效果”时自动关闭动画。
- **无外部资源**：字体全部来自系统回退栈，图片与图标均存放在本地 `assets/`，页面加载不依赖任何 CDN。

## 版本记录

| 版本 | 内容 |
| :--- | :--- |
| v1.0.0 | 完成作品集改版：双栏首屏、六项技能、三个作品、时间线、联系方式与响应式适配 |
| v1.1.0 | 首页新增版本更新提示条，页脚版本号升级，完善 README 访问地址与部署信息 |
## 相关文档

- [网站规划文档](website-plan.md)：板块与内容规划、页面结构图、风格与配色、给 AI 的关键提示词。

---

© 2026 张柯 · 四川传媒学院 · 计算机科学与技术
