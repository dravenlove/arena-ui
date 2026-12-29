# 棋赛状态插画 · Q 版奇幻

[摆放参数](layout.json) · [本批提示词和生成记录](manifest.json) · [前一组](../20261229-093020-chess-feedback/README.md) · [Drive 新增原图](https://drive.google.com/drive/folders/1SDLX-H2qQGOhRbTybiu1LEONI19oC1dd) · [Q 版历史预览](../../../../../../demo/history.html?style=chibi-fantasy)

2026 年 12 月 29 日。新增对局开始、轮到你、将军警报和超时四种状态。搭配此前的匹配、和局、战败、晋级、空奖励和胜利，本套共有 10 张 1254 × 1254 透明 PNG。点击图片可查看原图。

| 对局开始 | 轮到你 | 将军警报 | 超时 |
| --- | --- | --- | --- |
| [![对局开始 · 双马相逢](library/chibi-fantasy/chibi-chess-opening-knights-v1.png)](library/chibi-fantasy/chibi-chess-opening-knights-v1.png) | [![轮到你 · 执子提示](library/chibi-fantasy/chibi-chess-turn-bishop-v1.png)](library/chibi-fantasy/chibi-chess-turn-bishop-v1.png) | [![将军警报 · 受威胁的王棋](library/chibi-fantasy/chibi-chess-check-king-v1.png)](library/chibi-fantasy/chibi-chess-check-king-v1.png) | [![超时 · 落旗棋钟](library/chibi-fantasy/chibi-chess-timeout-clock-v1.png)](library/chibi-fantasy/chibi-chess-timeout-clock-v1.png) |

| 匹配中 | 和局 | 战败 |
| --- | --- | --- |
| [![匹配中 · 寻棋放大镜](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-search-pawn-v1.png)](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-search-pawn-v1.png) | [![和局 · 双兵天平](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-draw-balance-v1.png)](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-draw-balance-v1.png) | [![战败 · 倾倒的王棋](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-fallen-king-v1.png)](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-fallen-king-v1.png) |

| 晋级 | 暂无奖励 | 胜利 |
| --- | --- | --- |
| [![晋级 · 加冕金兵](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-promotion-crown-v1.png)](../20261229-093020-chess-feedback/library/chibi-fantasy/chibi-chess-promotion-crown-v1.png) | [![城垛空宝匣](../20261229-043607/library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png)](../20261229-043607/library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png) | [![棋马徽章胜利杯](../20261229-043607/library/chibi-fantasy/chibi-knight-victory-trophy-v1.png)](../20261229-043607/library/chibi-fantasy/chibi-knight-victory-trophy-v1.png) |

## 共用弹窗布局

以 96 × 96 像素为基准，原点在框的左上角。表中坐标对应整张方形 PNG 的左上角，保留原有透明内边距。目标框宽为 48 时，表中各项除以 2。

| 状态 | 素材 | 左上角 (x, y) | 边长 |
| --- | --- | --- | --- |
| `matchStart` | 对局开始 · 双马相逢 | (2, 2) | 91 |
| `yourTurn` | 轮到你 · 执子提示 | (13, 12) | 71 |
| `check` | 将军警报 · 受威胁的王棋 | (11, 10) | 74 |
| `timeout` | 超时 · 落旗棋钟 | (3, 4) | 91 |
| `matching` | 匹配中 · 寻棋放大镜 | (9, 6) | 80 |
| `draw` | 和局 · 双兵天平 | (2, -1) | 92 |
| `defeat` | 战败 · 倾倒的王棋 | (6, 6) | 85 |
| `promotion` | 晋级 · 加冕金兵 | (12, 10) | 73 |
| `empty` | 城垛空宝匣 | (8, 6) | 81 |
| `victory` | 棋马徽章胜利杯 | (1, -2) | 94 |

对局开始时，金星与两枚棋马都是独立轮廓。回合箭头和将军闪电也与主体分离，自动切图时需保留所有可见部分。天平与奖杯上移后，框外只剩透明余量。倒伏王棋取居中摆放，其余九个主体的底边接近 y=80。

## 检查记录

- 四张新图已在深色和奶油色底检查 48 和 64 像素缩略图，十张图均检查了 96 像素摆放。48 像素时红旗较小，建议在棋钟旁显示“超时”。未在微信小程序实机测试。
- 按 alpha 大于 8 估算主体边界，四张新图的主体均完整，实际占用范围超出原定中央三分之二。画布边缘存在极淡的低透明度像素。
- 本次通过 ChatGPT 内置图像工具手动追加 4 张，原图未改动。请求 1024 × 1024，模型版本和随机种子未报告。此前 4 次定时和 4 次手动调用分别保留。
