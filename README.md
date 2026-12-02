# Portfolio 2026 · Yuki Wen

根据 Figma「Portfolio 2026 · Yuki Wen」节点 `2290:1737` 制作的多页面静态个人网站。

- Figma: https://www.figma.com/design/Cmm1Lwu6OsHBDuNhVod9fW/Portfolio-2026-%C2%B7-Yuki-Wen?node-id=2290-1737
- 桌面基准: 1920px
- 响应式验收: 1440px、390px

## 主页面

- `index.html` — Home
- `about.html` — About Me
- `work.html` — My Works
- `products.html` — Product List
- `contact.html` — Contact me

## 产品详情页

产品列表中的 9 张卡片分别进入：

`shopmate.html`、`winc.html`、`chidi.html`、`smart-home.html`、`shopwhale.html`、`brand.html`、`air-detector.html`、`ai-social.html`、`shiguangque.html`。

详情内容使用 Figma 对应页面逐屏导出，共 76 个桌面屏；新增「品牌视觉与插画」详情页包含 12 个桌面屏和 12 个手机端内容段。

## 已实现

- 当前版本 Figma 的桌面与响应式布局
- 导航悬停与页面选中状态
- Work 卡片默认无阴影，悬停显示设计稿阴影
- 产品卡片可点击进入各自详情页
- 产品详情页顶部快捷导航同步当前项目
- Contact 页面为只读姓名、邮箱、电话/微信资料，不使用表单
- 滚动入场、产品卡片指针反馈与键盘焦点样式
- 拾光雀第 3 屏 6 个 IP 形象：按整段动画主体边界统一尺寸与留白；悬停带声音播放，浏览器拦截时降级为静音并可点击开启；同一时间只播放一个视频
- 产品卡悬停显示 `View case` 预览标签
- 产品详情页提供阅读进度、当前屏数动效和四段章节跳转
- 首页标题遮罩入场、双层光场跟随与 CTA 磁吸
- 产品卡到详情首屏的共享元素过渡
- 桌面导航选中胶囊跨页平滑过渡
- 页面进入与跨页过渡动效，以及克制的光晕和纸张噪点
- About 人像卡轻微 3D 倾斜，Contact 符号单次入场
- 9 个项目详情页均使用 390px 手机端原生叙事布局
- 手机端横滑画廊支持手势、页码、左右按钮和滚动吸附
- 桌面端继续保留原有大屏项目详情
- 移动端交互增强：筛选栏自动居中、章节导航滚动收起、图片淡入、触屏反馈与 IP 播放声波状态
- 全部图片、字体和页面资源本地化，无需构建即可部署

## 本地预览

直接打开 `index.html`。完整产品详情页较多，建议使用静态服务器预览。

## 当前未接入

- 简历 PDF：按你的要求暂不添加下载入口。
- 联系表单后端：当前 Contact 页面按设计稿仅展示资料。
