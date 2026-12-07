# 2026-12-08 每日素材

内置图像工具4次调用成功4张，无重抽、修图或缩放。固定图1536×1024不透明PNG；两张扩展实际1254×1254透明PNG（请求1024×1024），按实际北京时间归档。

| 风格 | 原图 | 用途 |
| --- | --- | --- |
| 深色金属 | [组件板](benchmark/ui-kit-board.png) | 固定UI对照 |
| 深色金属 | [装备图集](benchmark/equipment-atlas.png) | 固定8件装备 |
| Q版奇幻 | [空三角宝匣](library/chibi-fantasy/chibi-empty-triangle-reliquary-v1.png) | 空背包反馈 |
| Q版奇幻 | [新月双耳奖杯](library/chibi-fantasy/chibi-crescent-cup-trophy-v1.png) | 胜利结算 |

已检查解码、实际尺寸、alpha、物体完整性与历史页分类。空匣无内容，奖杯两侧孔隙抽样为真实透明。保留偏差：装备20%留白不足、背景非严格纯色；透明插画尺寸偏离请求，空匣上下及奖杯左右留白未完全达到15%。未重抽、缩放或去边，尚未完成多背景边缘测试与小程序接入验收。

固定题目与12月7日最近同提示词哈希样本并排比较，原文提示词、时间、哈希与观察见[manifest.json](manifest.json)。模型unreported、种子null；本次不是训练，随机差异可能影响结果，单次变化不能证明升级。

本次只改素材和数据，检查HTTP原图、索引与未改动的历史页风格分区逻辑，未运行页面代码回归。实际Drive同步另记assets/drive/sync-index.json。

[历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [当日Drive原图及提示词](https://drive.google.com/drive/folders/1s_kO-d_SW5ij0PPPrFR4xCD5H1J9zCnI)
