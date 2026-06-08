# Far Ideal

Far Ideal 会计师事务所官网，纯静态多页面站点，展示公司服务、团队介绍与联系方式。

## 技术栈

- HTML5
- CSS3（自定义样式，无框架）
- 原生 JavaScript
- Google Fonts（Merriweather、Source Sans 3）
- SVG 图标与 Logo

## 项目结构

```
farideal/
├── index.html          # 首页
├── services.html       # 服务介绍
├── about.html          # 关于我们
├── contact.html        # 联系方式
├── css/
│   └── styles.css      # 全局样式
├── js/
│   └── main.js         # 导航交互与当前页高亮
└── assets/
    ├── favicon.svg
    ├── logo.svg
    └── logo-icon.svg
```

## 本地预览

无需安装依赖，任选以下方式之一即可：

**直接打开**

在浏览器中打开 `index.html`。

**本地 HTTP 服务（推荐）**

```bash
# Python 3
python -m http.server 8080

# Node.js（需已安装 npx）
npx serve .
```

然后在浏览器访问 `http://localhost:8080`。

## 页面说明

| 页面 | 说明 |
|------|------|
| 首页 | 服务概览、优势介绍、行动号召 |
| Our Service | 税务、记账、咨询、审计、薪酬、财务报告等详细服务 |
| About | 公司使命、价值观与团队介绍 |
| Contact | 电话、邮箱、地址与营业时间 |

## 功能特性

- 响应式布局，适配移动端与桌面端
- 移动端汉堡菜单导航
- 当前页面导航高亮
- 语义化 HTML 与基础无障碍支持（ARIA）

## 许可证

© 2026 Far Ideal. All rights reserved.
