# 引用审查 CiteRev · 产品官网

本仓库托管 **引用审查 CiteRev** 的产品介绍首页，通过 GitHub Pages 发布：

- 官网：https://charlieliucc.github.io/citerev/
- 本仓库：https://github.com/charlieliucc/citerev

## 目录内容

```
citerev/                 # 产品官网（本仓库）
├── index.html           # 产品首页
├── logo.png             # 站点图标
├── vendor/              # Bootstrap Icons（图标字体，MIT）
├── LICENSE
└── README.md
```

## 相关仓库

代码与安装包已拆分到独立仓库：

- **网页应用**：[`citerev-web`](https://github.com/charlieliucc/citerev-web) — 纯前端 HTML / CSS / JS，在线使用 https://charlieliucc.github.io/citerev-web/
- **桌面版**（Windows / macOS，Electron）：[`citerev-desktop`](https://github.com/charlieliucc/citerev-desktop) — 发布页见其 Releases

## 历史提交与安装包

本仓库保留拆分前的提交、标签和 [历史 Releases](https://github.com/charlieliucc/citerev/releases)，旧安装包及其下载地址继续保留。当前分支仅维护产品官网，后续桌面版本在 [`citerev-desktop`](https://github.com/charlieliucc/citerev-desktop) 发布。官网下载入口指向[桌面版 2.0.0](https://github.com/charlieliucc/citerev-desktop/releases/tag/v2.0.0)。

## 本地预览

```bash
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 许可证

本项目基于 **MIT 许可证** 开源，可免费使用与修改。
