# 操作记录 History

## 2026-06-15 · 首版上线
- 读取 itinerary（`../美国旅程的各种材料给海关看待打印/build_itinerary.py`）作为事实基准，按真实停靠点定制语料。
- 生成 `index.html`：单页、Apple 风格、移动端友好；EN/中/双语三态切换、展开收起全部、iMessage 气泡多轮对话；每场景含「完整对话 / 对方可能这么说 / 我可以这么说 / 地道表达·注意」四块。
- 14 章覆盖：入境、Hertz 提车、加油、餐饮、酒店 check-in（含 Vegas resort fee 全颗粒度）、LA 观光、Vegas 赌场&秀场（含 MJ ONE）、羚羊谷&马蹄湾、黄石（野生动物距离规定）、问路、超市、应急（警察拦车礼仪/Hertz 救援/urgent care）、闲聊、摩托（可选）。
- 建仓 `qqluojxyxoo/us-roadtrip-english`（public）+ push + 开启 GitHub Pages（main /）。
- 验证线上 HTTP 200：https://qqluojxyxoo.github.io/us-roadtrip-english/
- 结构自检：14 章 / details 38↔38 / section 15↔15，全部闭合。

### git
- `上线：美西自驾英语情景语料手册（14 章中英双语）`

## 2026-06-15 · 高频章节加厚
- 应用户反馈，为 10 个高频/关键章节（入境/Hertz/加油/餐饮/酒店/Vegas/黄石/问路/超市/闲聊）各加一个「进阶 · 长句 & 更多情况」展开块。
- 新增两类样式：紫色 blk.adv（流利母语者长难句）+ 靛蓝 blk.var（同场景不同岔路，含 you/them 迷你对话 .sit）。
- 共加 10 个长句块 + 49 个情况分支卡。结构自检：details 48↔48 / section 15↔15，无未闭合标签。

### git
- `加厚高频场景：补长难句与同场景的更多情况`

## 2026-06-15 · 大扩充：细分场景 + 地道词 + 新章节
- 新增「🧠 地道词」模块(青色 blk.vocab):每个场景挑母语者真用的词,给用法+例句(perk/comp/on the house/tramway/top off/stock up/break-in 等)。共 19 个词汇块。
- 按用户点名补细分场景:买机油(Ch3)、McDonald's 得来速(Ch4)、山顶停车+tramway/LA超市/LA card room(Ch6)、Vegas perk词汇+buffet/High Roller/rideshare(Ch7)、和纳瓦霍向导聊人文历史(Ch8)。
- 顺 itinerary 补 3 个新章节:Ch14 盐湖城&里诺(Temple Square 传教士/里诺过夜)、Ch15 旧金山&硅谷(缆车/金门雾/渔人码头/SF防砸窗/Apple Park)、Ch16 洗衣&杂事(laundromat/CVS/SIM/理发/ATM)。摩托章顺延为 Ch17。
- TOC 同步加 c14–c17。结构自检:details 67↔67 / section 18↔18 / 词汇块 19 / 情况卡 49,无未闭合标签,无损坏 emoji。

### git
- `大扩充:补细分场景、地道词汇模块与旧金山/硅谷等新章节`

## 2026-06-15 夜 · 双语播客 + Cadence App（通宵自主交付）
- 把这套手册做成 **NotebookLM 式双语播客**：每章一集，Gemini 3.1 Flash TTS 配音（白女 Leda + 新闻小老弟 Zubenelgenubi，一女一男），豆包 ASR 逐句对齐出**精确时间戳双语歌词**。
- 内容产线 `podcast/`（已 gitignore，含豆包密钥）：`build_album.py` 编排，`doubao_asr.py` 对齐，`make_podcast` skill 配音，17 集双语脚本 Claude 手写。
- 发布到 `podcasts/`（`publish.sh` 拷干净内容，无密钥）→ GitHub Pages：`/podcasts/albums.json` + `/podcasts/us-roadtrip/epNN.{mp3,json}` + 封面。
- 配套 iOS App **Cadence**（`../播客App`，私有仓 qqluojxyxoo/cadence）：Apple Music 风、双语滚动歌词、离线下载、可扩展多专辑。

### git
- `上线播客内容：美国之旅双语播客前 5 集 + albums 目录`
