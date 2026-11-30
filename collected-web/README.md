# 全网收集的弹弹堂战斗美术参考图

本目录存放**从公开网页收集的战斗美术参考图**，与仓库根目录 `inetpub/wwwroot/Resource/` 下的原版游戏资源转储分开管理。

- 用途：武器美术风格对照、进化链形态参考、新武器外观参考。**这些是网页截图/图标合成图，不是可直接用于游戏运行的逐帧素材**；运行时素材仍以 `inetpub/wwwroot/Resource/image/arm/` 和 `dist/assets/weapon-*` 的原版导出图为准。
- 版权：图片版权归原作者 / 第七大道 / 各发布站所有，仅作为本地美术参考收集，不得用于商业分发。
- 收集日期：2026-11-30。
- 原版官网文章 http://ddt.wan.com/article/read/id/421.html 现已失效（返回 404 页面），图片经 Wayback Machine 快照（2019-01-09）取回。

## 目录与来源

### `official-article-421/` — 官方文章《主武器》配图（3 张）

来源：`https://ddt.wan.com/article/read/id/421.html`（经网页存档 `web.archive.org/web/20190109033404id_` 取回）
原图直链：`http://www.wan.com/Public/ueditor/php/upload/{文件ID}.jpg`

| 文件 | 内容 | 原图 ID |
|---|---|---|
| `64051423391762.jpg` | 真武器属性表（烈火 / 轰天 / 神风 / 雷霆 / 司马砸缸 / 牛顿水果篮 / 医用工具箱 / 畅通利器 / 黑白家电），左侧带武器图标 | 64051423391762 |
| `69911423391762.jpg` | 极武器属性表（9 把常规极武器），左侧带武器图标 | 69911423391762 |
| `63251423391762.jpg` | 神器属性表（爱心回力标 / 远古竹枪 / 牛头怪 / 疯狂小鸡），左侧带武器图标 | 63251423391762 |

### `weapon-guides/jiaochengzhijia/` — 武器进化链图标（11 张）

来源：《弹弹堂大冒险武器大全 全武器图鉴一览》`https://mip.jiaochengzhijia.com/article/192868.html`
原图直链：`https://img.jiaochengzhijia.com/uploadfile/2023/0104/{文件ID}.jpg`（需带 Referer 下载）
图面：每张三连图为该武器的基础 → 进阶 → 高阶外观；部分带「百度贴吧 / 弹弹堂大冒险吧」水印。

| 文件 | 武器（按图面判定） |
|---|---|
| `bomb-evolution.jpg` | 炸弹包（手雷袋） |
| `closestool-evolution.jpg` | 畅通利器（马桶塞） |
| `brick-evolution.jpg` | 司马砸缸（陶罐） |
| `fruit-basket-evolution.jpg` | 牛顿水果篮 |
| `gun-evolution.jpg` | 手枪 / 轰天类 |
| `appliance-evolution.jpg` | 黑白家电（电视 + 冰箱） |
| `boomerang-evolution.jpg` | 爱心回力标 |
| `gold-pot-evolution.jpg` | 金盆 / 聚宝盆类（+9/+10/+12 强化形态） |
| `medical-kit-evolution.jpg` | 医用工具箱（手术刀） |
| `boomerang2-evolution.jpg` | 回力标 / 天使翅膀类 |
| `remote-bomb-evolution.jpg` | 遥控炸弹 / 竹枪类 |

### `weapon-guides/yy-new-weapons/` — YY 弹弹堂 2 新武器（5 张）

来源：《YY弹弹堂2 2025新春超强武器震撼登场》`https://xxjj.yy.com/2412/599245914109.html`
原图直链：`http://img-game{,1,2,3,4,5}.yy.com/yyxxjj/2412/599245914109/{文件ID}.png`

| 文件 | 内容 | 原图 ID |
|---|---|---|
| `zhaocai-jinbao-set.png` | 招财进宝系列图标大集合（红包 / 元宝 / 福袋，含极 / 真形态） | 601344062180 |
| `zhaocai-jinbao-icon-extreme.png` | 极·招财进宝图标（78×78） | 601344062181 |
| `zhaocai-jinbao-icon-real.png` | 真·招财进宝图标（80×80） | 601344062182 |
| `niutouguai-icon.png` | 弹王牛头怪图标（78×78） | 601344062183 |
| `niutouguai-forms.png` | 牛头怪系列形态图（粉色 / 蓝色 / 火焰巨斧） | 601344062187 |

> 注：原页面另有 3 张 78×78 图标（ID 601344062184/185/186/188）与 `niutouguai-icon.png` 内容重复，未重复收集。

## 未采纳来源

- `a.4399.cn/gl/35995433_141546.html`：抓到的图片均为无关游戏截图（如"原神"视频封面），与弹弹堂战斗美术无关，未收录。
- 教程之家其余 `@crop@` 缩略图：为页面装饰 / 推荐位缩略图，非武器素材，未收录。

## 与原版转储的关系

原版 `inetpub/wwwroot/Resource/image/arm/` 已有 173 个武器目录（含 television/brick 及各自的 2/3/4 变体），覆盖了本目录里的绝大多数武器外观。本目录的价值在于：

1. 官方文章三张属性表把「真 / 极 / 神器」中文识别名与武器图标对应起来，可用于校准 `ASSET_INDEX.md` 里的名称识别。
2. 进化链图展示了同一武器的多阶形态，可用于外观切换功能的风格参考（注意不是原版逐帧图）。
3. YY 新武器（招财进宝、弹王牛头怪）不在原版转储里，属于后续版本武器，仅作参考。
