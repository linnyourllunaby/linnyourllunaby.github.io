# 个人简历网站

这是一个纯 HTML、CSS 和 JavaScript 的静态个人网站，包含首页、个人介绍、项目作品和联系方式四个页面，可直接用浏览器预览，也可以发布到 GitHub Pages。

## 本地预览

在文件管理器中打开 `index.html`。四个页面位于同一目录，导航链接使用相对路径。

## 发布到 GitHub Pages

1. 在 GitHub 创建一个 **Public** 仓库。若仓库名为 `你的用户名.github.io`，网站地址通常是 `https://你的用户名.github.io/`；也可以使用其他仓库名。
2. 将本目录中的所有文件和 `assets` 文件夹上传到仓库根目录，确认 `index.html` 位于根目录。
3. 在仓库的 **Settings → Pages** 中，将来源设置为 **Deploy from a branch**，分支选择 `main`，目录选择 `/(root)`，保存。
4. 等待 GitHub Pages 完成部署，再从 Pages 设置页打开网站地址。

## 网站资料

- 姓名：李麟
- 学校与专业：昆明理工大学，电子信息工程，2026级
- 项目：嵌入式基础与点亮 LED、LED 与按键挑战、RA4M2 MINI 串口通信与 OLED 显示
- 联系方式：仅展示 GitHub 主页，不展示邮箱或城市
- 首页装饰：昆明理工大学校徽与“明德任责，致知力行”校训图
- 作品集：三份嵌入式实验报告存放于 `assets/reports/`；三个 e² studio 工程压缩包存放于 `assets/archives/`
- 样式文件为 `assets/style.css`，移动导航脚本为 `assets/script.js`。

网站没有后端，不需要 npm、构建步骤或 API 密钥。页面引用的 Google Fonts 在没有网络时会自动回退到系统字体。
