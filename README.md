# Lumina Cam · 手机主屏幕安装（PWA）指南

本压缩包已包含完整的 PWA 配置，部署到任意 HTTPS 静态空间后，即可在 iPhone 或安卓手机上作为全屏应用安装使用，并直接调用前后摄像头。

## 文件说明

- `index.html`：Lumina Cam 实时滤镜相机主程序（已内置样片）
- `manifest.json`：应用名称、主题色与图标清单
- `sw.js`：离线缓存 Service Worker（首次打开后可秒开）
- `icons/icon-192.png`、`icons/icon-512.png`：桌面应用图标

## 第 1 步：上传到免费 HTTPS 空间（任选一种）

1. **Cloudflare Pages（推荐，国内访问较稳）**
   登录 Cloudflare → `Workers & Pages` → `Create` → `Pages` → `Upload assets`，直接上传解压后的文件夹，即可获得 `https://xxx.pages.dev` 链接。
2. **Netlify Drop（零配置最快）**
   打开 https://app.netlify.com/drop ，把解压后的文件夹拖进网页，立刻生成 `https://xxx.netlify.app` 链接。
3. **GitHub Pages**
   新建仓库并上传本目录所有文件 → `Settings` → `Pages` → 选择 `main` 分支根目录保存。

> **提示**：由于浏览器安全策略，实时摄像头权限只能在 `https://` 或 `localhost` 下开启；直接双击打开本地 `index.html`（`file://`）时默认仅能使用演示取景器。

## 第 2 步：安装到手机主屏幕

- **iPhone / iPad（Safari）**：用 Safari 打开部署好的网址 → 点击底部「分享」图标 → 选择「添加到主屏幕」→ 点击「添加」。
- **Android（Chrome / Edge）**：打开网址 → 点击右上角菜单 `⋮` → 选择「安装应用」或「添加到主屏幕」。

安装后点击桌面上的 **Lumina Cam** 图标即可全屏启动，首次授权摄像头权限后就能边取景边调滤镜拍照。
