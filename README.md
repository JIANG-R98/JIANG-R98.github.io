# 江江的个人主页

线上地址：<https://starvoid.top/>

静态站点，无构建步骤、无依赖。首页 `index.html` 单文件：入场时欢迎词居中、背后有一层跑马灯同色的淡光晕；波浪结束后欢迎语逐字退格，名字滑回目标位置并放大，只保留「江江」，下面四行文案和一个 GitHub 入口，页脚一行备案信息。背景是一层缓慢漂移的墨色点阵。中文 / 英文可切换，配色可选跟随系统 / 浅色 / 暗色，支持「减少动态效果」。

## 文件

```text
.
├── index.html            # 全部结构、样式、文案与动画
├── rings.html            # 独立页面：两条环形高架交错，纯 SVG、无脚本
├── favicon.ico           # 16/32/48 三尺寸图标，给不支持 SVG 图标的浏览器兜底
├── apple-touch-icon.png  # iOS 主屏图标 180x180（满幅，圆角由系统遮罩）
├── og-image.png          # 社交分享卡片图 1200x630
├── beian.png             # 页脚公安备案图标
├── robots.txt
├── sitemap.xml
├── .nojekyll             # GitHub Pages 不跑 Jekyll
└── README.md
```

## 本地预览

```bash
python3 -m http.server 8000
```

打开 <http://localhost:8000>。

## 代码结构

`index.html` 按顺序分四块：

1. `<head>`：meta、favicon，以及一段在首屏绘制前执行的内联脚本——先恢复 `site-theme`（避免主题闪断），再根据 `prefers-reduced-motion` 决定是否加 `intro` 类。
2. `<style>`：八个分区——① 设计变量 ② 页面基础 ③ 背景点阵 ④ 顶栏控制 ⑤ 首屏与文案 ⑥ 入场状态 ⑦ 页脚 ⑧ 减少动态。
3. `<body>`：顶栏（重播 / 主题 / 语言）、首屏与文案、页脚备案。
4. `<script>`：一个 IIFE，内部顺序为——元素引用、文案与元信息、运行状态、小工具、主题切换、文案更新、入场动画、语言切换与重播、启动。

入场靠三个类驱动：

- `html.intro`：入场中。欢迎词固定居中，光晕淡入，文案隐藏，名字缩到 `8.7vw`。
- `html.intro.grow`：第二阶段。光晕淡出，欢迎语从末尾逐字退格，名字放大回最终字号，文案浮现，渐变扫过文字。
- `html.intro.moving`：把名字放回文档流；脚本先记下居中位置，再用 FLIP 把它平移回目标处。

居中用 `position: fixed` + `translate(-50%, -50%)`；`width: max-content` 和 `white-space: nowrap` 保证窄屏也不折行。切到 `moving` 后脚本读取自然位置与居中位置，用一段 950ms 的 `transform` 补回差值，所以目标位置始终跟布局走，不需要写死坐标。

动画结束后 `endIntro()` 会取消动画、移除三个类、清掉所有内联样式，页面回到纯静态状态。

## 入场时间线

以中文首屏「嗨，可以叫我江江。」9 个字为例：

| 阶段 | 时长 | 构成 |
| --- | --- | --- |
| 逐字波浪 | ≈1.39s | 每字 680ms 缩放，按字数错开；同段 900ms 渐变；光晕 900ms 淡入 |
| 退格 + 滑回 + 文案 | ≈1.89s | 名字滑回 950ms；欢迎语逐字 200ms、间隔 50ms；文案 760ms/120ms 阶梯（延后 200ms）；渐变 1050ms/155ms+120ms 阶梯（同样延后 200ms） |
| 合计 | ≈3.27s | 之后清空内联样式，页脚再 600ms 淡入 |

相关常量都在 `playIntro()`、`playTextSweep()`、`revealCopy()` 里；`REVEAL_LEAD` 控制文案比名字滑动晚多少。改一处时长时，注意 `await wait(字数 × step + 680 + 160)` 这段衔接也要同步。

## 常见修改

- **文案**：所有双语文本都带 `data-zh` / `data-en`，属性值和元素初始文本要一起改。页脚的 GitHub 标签是固定文本，不参与切换。
- **名字**：改 `.name` 的 `data-zh` / `data-en` 和初始文本即可，样式不依赖字数。
- **渐变**：改 `:root`、`@media (prefers-color-scheme: dark)` 里的 `:root:not([data-theme="light"])`、以及 `:root[data-theme="dark"]` 三处 `--sweep-gradient`（暗色两处内容相同）。渐变只裁剪到文字上，背景始终是纯色。
- **欢迎词光晕**：颜色在 `--glow-gradient`，亮度在 `html.intro .hero-title::before` 的 `opacity`；淡入看 `glow-in`，横向漂移看 `glow-drift`。光晕是 `.hero-title::before`，靠 `isolation: isolate` 留在文字后面。
- **居中与滑回**：`html.intro .hero-title` 负责固定居中（`width: max-content` + `nowrap` 防止窄屏折行）；`html.intro.moving` 只把元素放回文档流，实际位移是 `playIntro()` 里读取前后两个 `getBoundingClientRect()` 算出的 FLIP，改目标位置不需要手调坐标。
- **欢迎语退格**：`playIntro()` 里的 `erase` 按「句号 → 欢迎语从后往前」逐字收宽度，改单字 200ms / 间隔 50ms 即可调整节奏。
- **文字裁切**：`.ch`、`.name`、`.line [data-zh]`、`.gh-label` 上的 `padding-block: 0.18em` 与 `margin-block: -0.18em` 必须成对保留，前者给渐变留绘制余量，后者抵消位移。
- **页脚**：两条备案必须在同一行。移动端靠 `clamp(8.5px, 2.5vw, 12px)` 收字号，`footer a` 上的 `white-space: nowrap` 不要去掉。入场时由 `html.intro footer` 隐藏（保留布局高度），入场结束后整段淡入 600ms。
- **默认语言**：脚本读 `localStorage.site-lang`，没有记录时用中文；切换后写入 `zh` / `en`。
- **默认主题**：没有 `site-theme` 记录时为 `auto`。要改初始值，同时改 `<head>` 脚本和 `let theme = 'auto'`，并同步菜单里的 `aria-selected`。
- **无 JS / 弱动态**：没有 JS 时不会加 `intro` 类，页面直接显示最终内容；也不写 `data-theme`，配色退回 CSS 媒体查询跟随系统。系统开启「减少动态效果」时跳过入场动画，并停掉背景点阵的漂移。

## 主题与背景

- 三档主题：`auto`（默认，不写 `data-theme`，跟随系统）、`light`、`dark`；选择存在 `localStorage.site-theme`。`<head>` 里的脚本在首屏绘制前恢复，避免主题闪断。
- `--bg` / `--fg` / `--muted` / `--dust` / `--line` 用 `@property` 注册成 `<color>`，切换时走 `:root` 上的 320ms 过渡；同时更新 `<meta name="theme-color">`（`#ffffff` / `#0f1011`）和 `color-scheme`。
- 暗色样式有两处：`@media (prefers-color-scheme: dark)` 下的 `:root:not([data-theme="light"])` 负责跟随系统，`:root[data-theme="dark"]` 负责手动暗色。新增或修改颜色时两处要同步，渐变、光晕、点阵、细边都在里面。
- 菜单是 `role="listbox"`，`aria-expanded` / `aria-selected` 跟着状态走；支持 ↑/↓、Home/End、Esc，点击外部或焦点移出会关闭。`auto` 会监听 `prefers-color-scheme` 变化并重绘。
- 背景点阵是 `body::before`：`radial-gradient` 画 0.8px 圆点、30px 平铺、整体透明度 0.14，110s 在 -72px/-48px 范围内往返漂移；`inset: -120px` 留出漂移余量。减少动态效果时保留点阵但停止动画。

## 图标与分享图

都取自头像图 `zhaojiang-photograph-watermark-2.jpeg`（5000x5000）：蓝底 `#012FA7`、白字 `#FFFFFF`、黄环 `#FFCC00`。

- **favicon**：`index.html` 里内联的 SVG 画的是标识中的黄色环——`viewBox` 64，蓝底圆角块 `rx=14`，环中心线 40.4x17.38、`rx=8.69`、描边 3.6（原图环 bbox 3000,1469,4300,2089，描边 100，比例 7.7%）。同几何的 `favicon.ico`（16/32/48）留给不支持 SVG 图标的浏览器。
- **apple-touch-icon.png**：180x180 满幅蓝底 + 黄环，不做圆角，iOS 自己套遮罩。
- **og-image.png**：1200x630，取完整三行构图（ZHAO / JIANG / 白条），源图裁 `(0,1088,5000,4272)` 后缩到 630 高，再贴到 1200 宽的纯色蓝底中央——底色一致，看不出拼接。

换图或改尺寸时，三个文件与 `index.html` 一起重算 `sha256`。分享卡片只在认 Open Graph 的平台生效（Telegram、Slack、Discord、X、飞书等），微信内置预览不读 `og:image`。

## rings.html

<https://starvoid.top/rings.html>：两条环形高架的俯视示意，只有灰度和细线，用来当安静的低干扰页面。

- 纯 SVG，无脚本、无图片；`viewBox="0 0 1600 1000"` + `preserveAspectRatio="xMidYMid slice"`，四条边都被视口切掉，任何比例下都看不到完整圆形。
- 几何：外径 620、路面宽 40、环心距 919；左下环心 `(361,335)`、右上环心 `(1219,665)`，两处交点在 `(641,888)` 与 `(939,112)`。
- 叠放：左下环 → 用底色粗描边擦断 → 右上环 → 桥下虚线。虚线是制图的「隐藏轮廓线」，只在被压住的那一小段沿内外边缘出现，表示路面在下面连着。
- 颜色全在 `:root` 变量里，明暗各一套（背景 `#f0f0f1` / `#141516`）；改圆心或半径后，隐藏线区间要按 `hidden_spans()` 的思路重算。

## 部署

当前线上在阿里云服务器（`starvoid.top`），Nginx 直接托管静态文件，改动只需替换 `index.html`。

- 上传前在本机算好 `sha256`，上传到 `/tmp` 后远端复核一致，再 `install` 到临时文件并原子改名，改动前留一份带时间戳的备份。
- 只上传静态文件；密码、令牌、证书私钥不进仓库，也不写进命令历史。
- `robots.txt`、`sitemap.xml`、`favicon.ico`、`apple-touch-icon.png`、`og-image.png`、`rings.html` 与 `index.html` 一起上传，同样校验 sha；全部放在站点根目录，由 Nginx 直接返回。
- 部署后自检：线上 `sha256` 与本地一致、首页 200、文件大小正确、中文/英文/重播/弱动态正常、页脚仍是一行、`favicon.ico` / `apple-touch-icon.png` / `og-image.png` / `beian.png` / `rings.html` 均为 200。

仓库 `JIANG-R98.github.io` 仍保留 GitHub Pages 的配置，但它不是当前线上来源；如果要推送，先确认是否要与服务器版本同步。
