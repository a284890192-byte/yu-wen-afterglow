# 《余温》AFTERGLOW

> 俯视角开放世界末日生存 · 长线叙事沙盒 · 作者 GG

**“末日不是一天，是一生。而你要在它的余温里，活过一代又一代。”**

本仓库用来存放《余温》的游戏设计与剧情文案。灵感来自《灾变前夜》(Cataclysm: DDA)、《僵尸毁灭工程》、《Rimworld》、《Kenshi》。

## 目录

| 文件 | 说明 |
|---|---|
| [`docs/game-script.md`](docs/game-script.md) | 完整游戏文案（世界观、四大纪元、五幕主线、传承系统、阵营、物品/事件/日志文本、结局、UI 提示语、商店页文案） |
| [`docs/game-design-plan.md`](docs/game-design-plan.md) | 完整游戏设计方案 GDD v1.0（资产与 3D 管线评估、三层循环、压缩历法、核心系统、UI 规范与 M0–M4 路线图） |
| [`docs/prologue-and-era1-questline.md`](docs/prologue-and-era1-questline.md) | 序章「崩塌」& 第一纪元「灰烬」完整任务链（第一、二幕主线 + 支线、对白、分支、跨纪元后果、奖励与日志） |
| [`demo/index.html`](demo/index.html) | 序章「崩塌」俯视角可玩试玩版（离线单文件 HTML：实时潜行/噪音/近战、FM 87.6 灯塔电台、生存背包、日志收集与三大主线抉择） |
| [`AGENTS.md`](AGENTS.md) | 给 AI 协作者看的说明：设定要点、写作规范、修改流程 |
| [`docs/character-designs.md`](docs/character-designs.md) | 8 位核心人物视觉设定稿（外貌、服装材质、台词、人物弧光、俯视角低模识别标志） |
| [`docs/3d-model-spec.md`](docs/3d-model-spec.md) | 全身 A-Pose 3D 低模与统一骨骼动画规范（供建模/绑骨与 WorkBuddy 协作使用） |
| `data/` | 程序与多 AI 直接读取的结构化数据表（`eras.json`、`factions.json`、`characters.json`、`locations.json`、`items.json`、`mutations.json`、`events.json`、`logs.json`） |
| [`prototype/index.html`](prototype/index.html) | WebGL2 无缝 3D 全图可存档 PWA 应用（240m×176m 八大区域 36 地标一键传送、全图 3D 鸟瞰、10 栋可推门进入剖切室内建筑、IndexedDB/本地多槽位存档、JSON 导入导出与离线安装支持） |
| [`assets/characters/codex.html`](assets/characters/codex.html) | 8 人角色图鉴页（离线可看，含人物小传与原文台词） |
| `assets/characters/lowpoly/` | 8 张俯视角游戏低多边形角色图 |
| `assets/characters/transparent/` | 8 张透明底角色贴图 |
| `assets/characters/solid/` | 8 张统一深灰纯色底角色贴图 |
| `assets/models/` | 林夏低多边形 3D 模型（GLB / OBJ / 预览图） |
| [`assets/maps/world-map.html`](assets/maps/world-map.html) | 世界地图扩展探索版（3200×2200、8 大区域、36 处可探索地点、类型筛选、探索进度、纪元切换、空壳尸群分布） |
| `assets/maps/world-map.png` | 俯视角低多边形世界地图概念图（含空壳尸群） |
| `assets/maps/world-map-expanded.png` | 扩展大范围俯视角低多边形世界地图概念图（8 大区域、发光森林、流民营地、机场列车与密集空壳尸群） |

## 角色视觉资产（WorkBuddy 协作产出）

- 依据 `docs/game-script.md` v2.0 与 `AGENTS.md` 提炼 8 位核心人物设定，未改动原有时间轴、阵营、人物关系与关键术语。
- 统一视觉基调：灰烬白 / 锈红 / 旧军绿 / 土褐，辉石青蓝与灯塔暖橙为唯二高饱和光色；角色图采用俯视角约 60° 正交视角、切面平涂低多边形。
- 陈烬保留原设定中「继任秩序守望／成为牧尸人」的双线余地。

## 核心设定速览

- **回响事件**：2041 年“深井”设施维度共振实验失控，灾变由此开始
- **四大纪元**：序章·崩塌 → 灰烬 → 余烬 → 重燃 → 新黎明（无尽）
- **传承系统**：角色会衰老、死亡，由子女、徒弟或同伴继承
- **四大阵营**：秩序守望、归田会、拾荒者联盟、回响教团（另有敌对的空壳之潮）
- **空壳进化**：空壳 → 潜伏者/嚎叫者 → 族群/巢母 → 共鸣体 → 觉醒者

## 版本

- v2.0：取消“7 天”限制，改为跨越数十年、多代人的长线史诗
- v1.0：初版文案
