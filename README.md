# 梗图集人格鉴定

> 48 道情境题 + 4 道场外题，测出你最像哪套梗图集。
> 不测你优不优秀，只测你平时怎么活。

一个纯静态、无后端、不收集答案的娱乐向人格测试。四轴计分，16 套常规结果 + 2 个隐藏结局；结果页包含五张梗图卡、答题依据、日常名场面、搭子/相克、今日小任务和 1080×1440 分享卡。

- 在线体验：<https://778672151.github.io/meme-pack-test/>
- 完整流程：52 步（48 道计分 + 4 道场外），约 8 分钟
- 结果：16 套常规 + 2 个隐藏结局
- 隐私：答案只在当前页面内存里，刷新即清空；只把静音偏好写入 `localStorage`

## 这是什么

不是 MBTI 官方测试，也不是临床量表。它借用四轴（EI / SN / TF / JP）的结构，把题目换成更具体的生活情境：周五晚突然空出来、手机剩 3%、待办清单、群聊红点、朋友临时改计划。

每题四个选项都按「不同角度」写，不按「聪明 / 不聪明」写。计分时四个选项权重为 `+2 / +1 / -1 / -2`，正数指向每轴左极（E / N / F / J），负数指向右极（I / S / T / P）。

结果页会给：

- 类型码、梗图集名和一句话
- 四轴百分比与「答题依据」：哪道题、哪个选项把你推到了这一侧
- 五张梗图卡：今日状态、出行现场、社交现场、内心天气、生活态度
- 日常名场面、隐藏技能、电量黑洞、搭子 / 相克、今日小任务
- 意林体翻译、B 站评论体、场外题回放
- 分享卡下载与文案复制

## 在线体验

稳定地址（GitHub Pages）：

<https://778672151.github.io/meme-pack-test/>

这是免费公网托管，不需要登录，不收集答案。首次进入请先点一下页面上的「开始翻我的梗图」，浏览器才会允许播放音频；不想听可以随时点右上角的音效开关。

## 本地运行

要求 Node.js 18+（建议 20 或 22）。

```bash
npm install
npm run dev
```

打开 <http://127.0.0.1:4173>。端口被占用时：`PORT=4174 npm run dev`。

不要直接双击 `index.html` 用 `file://` 打开：页面使用 ES modules，浏览器会拦截本地模块加载。请用 `npm run dev` 或 `npm run build` 后的静态服务器。

## 质量门禁

```bash
npm test            # 单元 + 内容一致性：计分、52 题结构、16+2 结果、权重与涂鸦引用
npm run test:a11y   # Playwright + axe：桌面 / 手机 / 320px 小屏
npm run build       # 生成并校验 dist/
npm run test:deploy # 复用 dist/，挂到 /bami-test/ 子路径跑部署冒烟
npm run test:e2e    # 完整 52 题流程、五卡、分享卡、移动端、两个隐藏结局
npm run font:check  # 检查展示字体是否覆盖当前全部文案
```

最近一次本地验证（2026-11-30）：

- `npm test`：29/29 通过。
- `npm run font:check`：1167 个唯一字符全部覆盖。
- `npm run build`：11 个文件，502,660 bytes；`app.js` 174,482 bytes，`main.css` 46,459 bytes。
- `npm run test:e2e`：首页、52 题、结果页、五卡、分享卡 PNG 下载、声音开关、移动端、量子态与静音结局全部通过。
- `npm run test:a11y`：桌面 1440、移动 390、小屏 320 共 9 个状态；WCAG serious/critical 为 0，横向溢出为 0，触摸目标均 ≥24px。
- `npm run test:deploy`：`dist/` 挂 `/bami-test/` 子路径，HTML/CSS/JS/字体/favicon/OG 全部 200；分享卡 1080×1440 下载成功。

`test:a11y` 报告在 `tests/reports/a11y.json`。`incomplete`（如 `color-contrast`、`label-content-name-mismatch`）是人工复核项，不是 violation；门禁只看 `serious` / `critical`。

浏览器测试默认使用 Windows Edge：

```text
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

其他环境可设置 `EDGE_PATH`。`test:a11y` / `test:e2e` 默认访问 `http://127.0.0.1:4173`，可用 `BASE_URL` 覆盖；跑之前先 `npm run dev`。`test:deploy` 只复用现有 `dist/`，不会自动构建。

## 计分

- 四轴，每轴 12 道计分题，共 48 题；每题 4 个选项，权重 `+2 / +1 / -1 / -2`。
- 每轴原始分范围 `[-24, +24]`。展示为左极百分比：`round(50 + score / 24 * 50)`，限制在 `1–99`。
- 结果清晰度 = 四轴 `|score| / 24` 的平均值；只称「结果清晰度」，不称准确率。
- 「答题依据」取该轴上绝对值最大的已选选项，展示题目、选项和方向。
- 隐藏结局优先级：四道场外题同时命中 `stay / sleep / paused / noRestart` → 人间静音模式；否则四轴 `|score|` 全部 ≤ 4 → 量子态梗王。

题序：每 12 道计分题后插一道场外题。

```text
1–12 计分 · 13 场外 · 14–25 计分 · 26 场外
27–38 计分 · 39 场外 · 40–51 计分 · 52 场外
```

## 隐私与边界

- 答案只存在当前页面内存里，刷新即清空；不上传、不写数据库。
- 只把静音偏好写入 `localStorage`，不保存答题内容。
- 结果页和分享卡都标注「娱乐向 · 非心理诊断」。
- 不编造研究结论，不承诺运势，不做性别 / 地域 / 职业 / 学历 / 身材 / 年龄攻击。
- 这是娱乐测试，不是心理测量工具，也不构成任何诊断或建议。

## 可访问性

- 键盘：答题页按 `1`–`4` 选择，按 `←` 返回上一题；Tab 焦点有可见描边。
- 首个 Tab 会出现「跳到正文」链接。
- 尊重系统 `prefers-reduced-motion`，页面过渡、卡片揭示与平滑滚动会降级。
- 音频需要用户手势解锁；不支持 Web Audio 时静默降级，不影响答题。

## 目录

```text
.
├─ index.html                 页面外壳与社交 meta
├─ netlify.toml               Netlify 构建、缓存与安全头
├─ vercel.json                Vercel 构建、缓存与安全头
├─ .github/workflows/pages.yml GitHub Pages 构建与发布
├─ assets/
│  ├─ css/main.css            Risograph 贴纸风样式与响应式
│  ├─ fonts/                  Smiley Sans 子集 + OFL 许可
│  ├─ fonts-src/              原始完整字体（不参与构建）
│  ├─ img/                    favicon 与构建用 OG 图
│  └─ js/
│     ├─ app.js               状态机、答题、揭示、分享卡交互
│     ├─ views.js             首页 / 答题 / 加载 / 结果模板
│     ├─ scoring.js           四轴计分、隐藏结局、答题依据
│     ├─ audio.js             纯 Web Audio 音效与 BGM
│     ├─ art.js               41 个原创粗线条 SVG 涂鸦
│     ├─ share.js             1080×1440 分享卡 Canvas 绘制
│     └─ data/
│        ├─ questions.js      48 道计分 + 4 道场外
│        └─ results.js        16 套常规 + 2 个隐藏结果
├─ scripts/
│  ├─ serve.mjs               本地静态服务器
│  ├─ build.mjs               esbuild 打包、产物校验与静态托管文件
│  ├─ check-font-coverage.mjs 子集字体覆盖检查
│  ├─ make-marketing.mjs      Playwright 渲染营销图
│  └─ subset-font.mjs         按文案子集化展示字体
├─ tests/                     单元、内容、E2E、a11y、部署冒烟
├─ marketing/                 小红书封面、OG 图、配图与文案
├─ research/meme-bank.md      热梗来源、风险与文案研究
├─ docs/creative-spec.md      创作与工程规格
└─ dist/                      构建产物（npm run build 生成）
```

## 免费部署

### GitHub Pages（当前线上地址）

线上仓库：`778672151/meme-pack-test`，只放构建后的 `dist/`。更新时执行 `npm run build`，把 `dist/` 内容推到仓库根目录，Pages 会自动发布。

源码仓库保留 `.github/workflows/pages.yml`，也可以在 Settings → Pages 把 Source 设为 GitHub Actions，推送 `main` 后自动构建。站点使用相对路径，子路径部署也能工作；构建会生成 `.nojekyll` 和 `404.html`。

### Netlify

1. 把项目推到 GitHub，或在 Netlify 里直接拖拽构建后的 `dist/`。
2. 仓库部署时使用仓库根目录的 `netlify.toml`：构建命令 `npm run build`，发布目录 `dist`，Node 20。
3. 部署完成后会得到一个 `*.netlify.app` 免费地址。

### Vercel

1. 导入仓库，根目录保持项目根目录。
2. Vercel 会读取 `vercel.json`：构建 `npm run build`，输出 `dist`。
3. 部署完成后会得到一个 `*.vercel.app` 免费地址。

### Cloudflare Pages

1. 连接 Git 仓库，构建命令 `npm run build`，输出目录 `dist`。
2. `scripts/build.mjs` 会生成 `dist/_headers`，Cloudflare Pages 会直接读取。
3. 也可以在控制台直接上传 `dist/` 文件夹。

## 素材说明

- 插画：`assets/js/art.js` 中的 41 个原创 SVG 涂鸦，无外部图片、无影视剧照、无他人肖像。
- 音频：`assets/js/audio.js` 运行时合成，不含外部音频文件，也不使用可识别版权旋律。
- 字体：Smiley Sans，遵循 SIL Open Font License 1.1；子集与许可全文在 `assets/fonts/`，原始完整字体在 `assets/fonts-src/`。
- 营销图：`marketing/xiaohongshu-cover.png`（1080×1440）、`marketing/og.png`（1200×630）。
- 小红书图文：`marketing/xiaohongshu-copy.md`，含封面选题理由、标题备选、正文、标签、配图顺序和发布前检查。

## 已知限制

- 打包后的 JS/CSS 文件名不带内容 hash，缓存时间不能设得太长；部署后如果看到旧版本，先强制刷新一次。
- 浏览器测试依赖本机 Edge；CI 没装浏览器时只跑 `npm test` 和构建。
- 音频只验证了开关、解锁与运行，没有做真人听感验收；不同设备的音色与音量会有差异。
- 结果内容为娱乐向文案，不是临床量表，不提供人格诊断。
