# HelloWorld 问候助手 · SaaS 落地页

一个完整 SaaS 落地页的单文件实现：输入称呼 → 选择中文 / English → 生成问候 → 一键复制。
页面从上到下依次是导航、首屏、收益、功能、流程、演示、可信依据、CTA、方案、FAQ、联系与页脚。

**在线预览**：部署后填入 Vercel 地址（见下文「部署」）。

## 特点

- 单个 `index.html`：样式与脚本内嵌，无外部依赖、无构建步骤
- 演示区真实可操作：生成、双语切换、复制（失败时给出选中复制的手动办法）
- 响应式：桌面三列、手机单列，375px 宽度下无横向滚动
- 内容诚实：没有真实用户评价时不编造证言、人数与客户 Logo
- 免登录、无统计、输入不保存（全部在浏览器内完成）

## 目录

```
hello-landing/
├── index.html   # 全部页面：样式、交互、文案
└── README.md
```

只有 `index.html` 会参与部署，README 不影响站点。

## 本地预览

直接双击 `index.html`，或用任意静态服务器打开：

```bash
python3 -m http.server 5173
# 浏览器访问 http://localhost:5173/index.html
```

## 部署到 Vercel

1. 在 Vercel 选择 **Add New → Project**，导入本仓库 `hello-landing`
2. **Framework Preset** 选 `Other`
3. **Root Directory** 保持仓库根目录，**Build Command** 留空，**Output Directory** 也留空
4. 点击 **Deploy**，完成后访问生成的域名，并用手机再打开一次

因为是纯静态单文件，Vercel 不需要任何构建配置；GitHub 上每次提交都会触发重新部署。

## 改哪里

| 想改的内容 | 位置 |
| --- | --- |
| 主色、背景、圆角、最大宽度 | `index.html` 顶部 `:root` 变量（`--blue-600`、`--bg`、`--radius`、`--max`） |
| 品牌名与导航 | `index.html` 中 `<header>` 区块 |
| 首屏标题与说明 | `<section class="hero">` |
| 问候句式 | 脚本内 `buildGreeting()`：中文 `你好，{称呼}！` / 英文 `Hello, {称呼}!` |
| 方案与 FAQ | `<section class="pricing">`、`<section class="faq">` 中的普通文本 |
| 隐私与条款 | 页脚 `<details>` 内的说明文字 |

配色集中在变量里，改 `--blue-600` 一处即可整体换主色。

## 交互说明

- **生成**：点击「生成问候」或在输入框按回车；称呼留空时默认「朋友 / friend」
- **切换语言**：中文与 English 分段按钮，已生成的结果会同步更新
- **复制**：优先 `navigator.clipboard`，失败时回退 `document.execCommand('copy')`；两者都失败则提示选中文字手动复制，并自动选中结果
- **FAQ**：手风琴，同一时间只展开一项
- **移动端菜单**：860px 以下收进汉堡按钮，点击导航项或按 Esc 自动关闭

## 说明

本项目为课堂实训作品，用于练习「一句话 → 完整页面 → GitHub → Vercel」的流程，不是商业产品，也未接入账号、支付或后端服务。
页面中的「进阶功能」为规划中的设想，尚未实现。
