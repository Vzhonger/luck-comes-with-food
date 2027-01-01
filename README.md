# 食来运转

**网页版在线体验：<https://vzhonger.github.io/luck-comes-with-food/>**

> **你可以从这里开始环游世界，点击“开始飞行”，让胃先出发，你可以查看到真实的食谱，今天，就把远方的味道带到厨房。**
>
> Start a journey around the world right here. Tap **“开始飞行 / Start Flying”** and let your stomach go first — browse real recipes, and bring the taste of faraway places into your kitchen today.

《食来运转》网页版：抖音兴趣卡落地页的最新版，原样搬到浏览器里。

## 怎么玩

- 打开 `index.html`（或 GitHub Pages 链接），地球会自动转起来，随机落到一个地方。
- **随机飞行**：地球替你决定。落到哪儿，就在哪儿吃。
- **我来点菜**：按地方 / 按吃不惯的 / 按时间三条筛子挑；打开「用我有的」只看冰箱里配得出的菜。
- **AI 私厨**：离线规则推荐，只从收录的 120 道里挑，不编新菜；能听懂口味、时间、人数、手头食材。
- **探索**：按地区翻，或直接搜菜名、地方、食材、做法步骤。
- **箱底**：收藏、味蕾（六维口味滑条）、我的版本（改食材 / 改比例 / 改做法）、记录（我做了这道）、我的冰箱。
- 所有数据只存在你自己的浏览器（localStorage），不上传、不分享。
- 背景音乐沿用抖音兴趣卡的配乐（对应 `BgmConfig: auto_play / landing continue / ducking 0.2`）：首次触碰页面后自动起播、循环，右上角小圆钮可静音。

## 内容

- 120 道真实食谱，22 个地域；每道有中文名、外文原名、地方、钩子、食材、做法步骤与过敏风险提示。
- 菜名 / 做法用 851 GBai 马克笔体，外文原名用 Qwigley（SIL OFL 1.1），正文为系统字体。
- 菜图来自 Wikimedia Commons（CC0 / Public Domain / CC BY / CC BY-SA）；食谱文本改写自 Wikibooks、HowToCook、UniTools 等公版 / 开放许可来源。
- 字体、图片均随仓库打包，离线可用；无需后端。

## 本地预览

直接双击 `index.html`，或在本目录起一个静态服务器：

```bash
python -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

## 许可

- 代码：MIT（见 `LICENSE`）
- 本项目自写的文案与数据：CC0 1.0
- 第三方菜谱、菜图、字体遵循各自来源许可；详见原项目 `dark-dish-lab` 的 `SOURCES.md`。
