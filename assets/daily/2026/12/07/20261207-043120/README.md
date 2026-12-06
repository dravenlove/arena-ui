# 2026-12-07 每日素材

内置图像工具4次调用成功4张，无重抽、修图或缩放，按实际北京时间归档。两张固定图为1536×1024，两张头像实际为1254×1254（请求1024×1024），均为不透明原始PNG。

| 风格 | 原图 | 用途 |
| --- | --- | --- |
| 深色金属 | [组件板](benchmark/ui-kit-board.png) | 固定UI对照 |
| 深色金属 | [装备图集](benchmark/equipment-atlas.png) | 固定8件装备 |
| Q版奇幻 | [卷须守望者](library/chibi-fantasy/chibi-moustached-warden-portrait-v1.png) | 角色头像 |
| Q版奇幻 | [银发短鲍伯炼金师](library/chibi-fantasy/chibi-silver-bob-alchemist-portrait-v1.png) | 角色头像 |

已检查解码、实际尺寸、alpha、头部完整性与历史页分类数据。保留偏差：装备20%留白不足、背景非严格纯色；头像实际尺寸偏离请求，炼金师转头方向相反，守望者青色边缘较宽。头部与头饰完整，顶部留白约12%–13%，肩胸底部截断属于半身构图。尚未做圆形头像裁切和小程序控件接入验收。

固定题目与12月6日最近同提示词哈希样本并排比较，原文提示词、时间、哈希及观察见[manifest.json](manifest.json)。模型unreported、种子null；本次不是训练，随机差异可能影响结果，单次变化不能证明升级。

本次只改素材和数据，检查HTTP原图、索引与未改动的历史页风格分区逻辑，未运行页面代码回归。实际Drive同步另记assets/drive/sync-index.json。

[历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [当日Drive原图及提示词](https://drive.google.com/drive/folders/1SK4yK1PX6KtqOv-rkZm5oBh8Fryj5R9b)
