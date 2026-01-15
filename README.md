# 我的待办清单 (My Todo List) PWA

这是一个简单的待办清单应用，支持离线使用（PWA）。

## 🚀 如何发布到网上（让手机随时可用）

要让手机随时随地都能访问，你需要将这个项目“部署”到互联网上。推荐使用 **Netlify** 或 **Vercel**，它们都是免费且简单的。

### 方法一：使用 Netlify Drop (最简单，无需 Git)

1. 打开 [Netlify Drop](https://app.netlify.com/drop)。
2. 打开你的电脑文件夹：`/Users/chaojunwen/vibe_coding/first_project`。
3. 将整个 `first_project` 文件夹直接拖拽到 Netlify 的网页上传区域。
4. 等待几秒钟，它会给你一个网址（例如 `https://modest-wing-xxxx.netlify.app`）。
5. **在手机上打开这个网址**，即可使用，并且可以安装到主屏幕。

### 方法二：使用 GitHub Pages (推荐，方便更新)

1. 在 GitHub 上创建一个新仓库。
2. 将本地代码推送到 GitHub：
   ```bash
   git remote add origin <你的GitHub仓库地址>
   git push -u origin main
   ```
3. 在 GitHub 仓库设置中开启 Pages 功能。

## 📱 功能特性

- ✅ **添加/删除任务**
- ✅ **标记完成**
- ✅ **数据自动保存** (localStorage)
- ✅ **离线使用** (PWA Service Worker)
- ✅ **安装到手机桌面**

## 📂 文件结构

- `index.html`: 主页面逻辑
- `sw.js`: Service Worker (离线缓存)
- `manifest.json`: App 配置 (图标、名称)
- `icon.svg`: App 图标
