# 棋赛反馈插画 · Q 版奇幻

[摆放参数](layout.json) · [四张追加素材的生成记录](manifest.json) · [早间批次](../20261229-043607/manifest.json) · [Drive 原图](https://drive.google.com/drive/folders/11XFsxWmbf1YTCsfL3Zsm38iCNvzT1rAM) · [Q 版历史预览](../../../../../../demo/history.html?style=chibi-fantasy)

2026 年 12 月 29 日。新增匹配中、和局、战败、晋级四种状态，配套使用早间的空宝匣与胜利杯。六张均为 1254 × 1254 透明 PNG。

| 匹配中 | 和局 | 战败 |
| --- | --- | --- |
| [![匹配中 · 寻棋放大镜](library/chibi-fantasy/chibi-chess-search-pawn-v1.png)](library/chibi-fantasy/chibi-chess-search-pawn-v1.png) | [![和局 · 双兵天平](library/chibi-fantasy/chibi-chess-draw-balance-v1.png)](library/chibi-fantasy/chibi-chess-draw-balance-v1.png) | [![战败 · 倾倒的王棋](library/chibi-fantasy/chibi-chess-fallen-king-v1.png)](library/chibi-fantasy/chibi-chess-fallen-king-v1.png) |

| 晋级 | 暂无奖励 | 胜利 |
| --- | --- | --- |
| [![晋级 · 加冕金兵](library/chibi-fantasy/chibi-chess-promotion-crown-v1.png)](library/chibi-fantasy/chibi-chess-promotion-crown-v1.png) | [![城垛空宝匣](../20261229-043607/library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png)](../20261229-043607/library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png) | [![棋马徽章胜利杯](../20261229-043607/library/chibi-fantasy/chibi-knight-victory-trophy-v1.png)](../20261229-043607/library/chibi-fantasy/chibi-knight-victory-trophy-v1.png) |

## 同一弹窗里的对齐方式

以 96 × 96 像素为基准，原点在框的左上角。表中坐标控制整张原图，保持原有透明内边距，不用抠图。若目标框宽为 48，所有数值除以 2。

| 状态 | 素材 | 左上角 (x, y) | 边长 |
| --- | --- | --- | --- |
| `matching` | 匹配中 · 寻棋放大镜 | (9, 6) | 80 |
| `draw` | 和局 · 双兵天平 | (2, -1) | 92 |
| `defeat` | 战败 · 倾倒的王棋 | (6, 6) | 85 |
| `promotion` | 晋级 · 加冕金兵 | (12, 10) | 73 |
| `empty` | 城垛空宝匣 | (8, 6) | 81 |
| `victory` | 棋马徽章胜利杯 | (1, -2) | 94 |

天平和奖杯需要略微上移，框外仅裁去透明余量。倒下的王棋较宽，单独居中以保留十字顶饰。其余五个主体的底边都接近 y=80。

## 检查记录

- 已在深色和奶油色背景下检查 48、64 像素缩略图和 96 像素摆放效果。48 像素时倒下的王棋裂纹较细，建议搭配游戏内的状态文字。未在微信小程序实机测试。
- 以 alpha 大于 8 估算主体。四张新图的轮廓均完整，主体超出原定中央三分之二范围，画布边缘有极淡的低透明度像素。
- 本次使用 ChatGPT 内置图像工具手动追加 4 张。请求 1024 × 1024，保存工具返回的原始文件，未重抽。实际模型版本与种子未报告。早间 4 次定时调用单独保留。
