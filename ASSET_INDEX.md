# 资源索引

本次由组织账号整理资源路径；原文件与历史提交保留，未将原始素材作者改为整理者。

## 界面

所有路径相对于仓库根目录。

- 铁匠铺：`inetpub/wwwroot/gunny/ui/vietnam/swf/store.swf`
- 背包：`inetpub/wwwroot/gunny/ui/vietnam/swf/bagAndInfo.swf`（注意大小写）
- 房间：`inetpub/wwwroot/gunny/ui/vietnam/swf/room.swf`
- 战斗：`inetpub/wwwroot/gunny/ui/vietnam/swf/game.swf`、`gameII.swf`
- 结算：同目录 `gameOver.swf`
- 音效包：`inetpub/wwwroot/gunny/audio.swf`
- 地图/角色/武器/道具：`inetpub/wwwroot/Resource/image/`

界面包为越南语本地化；无字图片可复用。SWF需要导出符号和帧，不能直接作为PNG使用。

## 两把武器

| 中文识别名 | Pic | 模板ID | 普通弹 | 大招 | SpecialII |
|---|---|---|---|---|---|
| 黑白家电 | television | 7014 / 7111 | 321 | 331 | 881 |
| 司马砸缸 | brick | 7010 / 7107 | 381 | 391 | 951 |

名称识别对应TV/冰箱、陶罐外观；中文品质名不能仅根据VIP或Quality猜测。

根目录 `inetpub/wwwroot/Resource/image/arm/` 下：

- `television/00.png`、`television/1/icon.png`
- `television/1/0/show.png`、`television/1/0/game.png`、`television/1/1/game.png`
- `brick/00.png`、`brick/1/icon.png`
- `brick/1/0/show.png`、`brick/1/0/game.png`、`brick/1/1/game.png`

另有 television2/3/4、brick2/3/4 变体目录；brick基础目录还有3/5/7/9子目录，不能无依据把数字当作强化等级。

## 追踪依据

- `inetpub/wwwroot/Request/TemplateAlllist.xml`：TemplateID、Pic、Property1/2。
- `inetpub/wwwroot/Request/bombconfig.xml`：Common、CommonAddWound、CommonMultiBall、Special、SpecialII。
- `inetpub/wwwroot/Request/BallList.xml`：FlyingPartical、BombPartical、Crater、ShootSound、BombSound。
- XML可能zlib压缩，先解压。

黑白家电：321/331的发射音效110/109、爆炸100/099；
司马砸缸：381/391的发射116/113、爆炸107/105。

## 完整性

武器基础图标、展示图、战斗图集存在。
配置相关SWF和地形坑图必须逐项检查；不能从一张icon推断整套武器完整。
详细逐文件存在/缺失记录见后续机器清单。

