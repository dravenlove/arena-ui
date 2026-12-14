# 2026-12-15 每日素材

内置图像工具4次调用成功4张，按实际北京时间归档。原始字节保留，无重抽、修图或缩放。

| 风格 | 原图 | 实际尺寸 | 背景与用途 |
| --- | --- | --- | --- |
| 深色金属 | [组件板](benchmark/ui-kit-board.png) | 1536×1024 | 不透明固定UI对照 |
| 深色金属 | [装备图集](benchmark/equipment-atlas.png) | 1536×1024 | 不透明固定8件装备 |
| Q版奇幻 | [扇贝空宝匣](library/chibi-fantasy/chibi-empty-scallop-reliquary-v1.png) | 1254×1254 | 透明空状态插画 |
| Q版奇幻 | [桂叶杯奖杯](library/chibi-fantasy/chibi-laurel-cup-trophy-v1.png) | 1254×1254 | 透明胜利结算插画 |

两张扩展请求1024×1024，实际均1254×1254，alpha范围0–255。已核对脚间与两个把手孔的小片区为alpha0；空匣内底、杯腔和杯身材质采样alpha253，非透明孔，也非完全不透明255。可见主体完整，空匣无内容，桂叶片数多于每枝3片要求。

保留偏差：主轮廓alpha>8边界下，空匣上下与奖杯左右未达15%留白；低alpha杂点使所有非零alpha边界接近/触及画布外缘，严格全透明边距不成立。边缘有少量暖色碎点，未清理或重抽。尚未验收不同底色合成、小程序布局或缩小辨识。

两个固定题目与12月14日最近同提示词哈希输出并排比较：UI由48级VALERIA改42级CHAMPION，恢复背包青色选中、导航变6项且OVERVIEW金色选中，底部控件状态标签变化；装备纹饰与连接结构变化。装备仍8件完整，但20%格内留白不足、背景非严格纯色。原文提示词、时间、哈希与逐图观察见[manifest.json](manifest.json)。模型unreported、种子null；本次不是训练，随机差异可能影响结果，单次变化不能证明升级。

本次只改素材和数据，检查HTTP原图、索引及未改动历史页风格分区逻辑，未运行页面代码回归。实际Drive同步另记assets/drive/sync-index.json。

[历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [当日Drive原图与提示词](https://drive.google.com/drive/folders/18Hq0gkh8HWHmijVWxix7Y-5eq7rmMH2a)
