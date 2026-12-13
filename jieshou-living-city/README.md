# 界首 Living City

一个可通过 GitHub Pages 免费发布的单页三维城市漫游样板。

## 功能
- Three.js 真三维场景与 OrbitControls
- 可旋转、缩放、平移观察
- 程序化建筑立面、阳台、门面、空调外机、屋顶设备
- 有车身、车窗、轮胎、轮毂、车灯的动态汽车
- 动态行人、街树、公交站、路灯、交通灯、喷泉和道路标线
- 白天 / 黄昏 / 夜景切换、四季植被切换
- 交通速度、暂停与图层开关

## 发布到 GitHub Pages
1. 用自己的 GitHub 账号创建公开仓库，建议命名 `jieshou-living-city`。
2. 上传本项目全部文件（包括隐藏的 `.github` 目录）。
3. 打开仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **GitHub Actions**。
5. 等待 Actions 工作流完成，Pages 会提供公开网址。

玩家访问公开网址不需要 GitHub 登录。

## 技术说明
- 无构建步骤，GitHub Pages 可直接托管 `index.html`。
- Three.js 与 OrbitControls 从 jsDelivr CDN 加载，因此首次打开需要网络。
- 这是程序化三维街区概念样板，不是界首人民路逐栋实景测绘数据；后续可替换为真实测绘与高精度模型。
- 建议使用最新版 Chrome / Edge，并开启硬件加速。
