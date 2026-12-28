# Arena UI · 2026 年 12 月 29 日

[生成清单与提示词](manifest.json) · [Drive 分风格原图](https://drive.google.com/drive/folders/1ifVWqfkczmnp7ZV1pNxBYcXdc8j9VJBK) · [Q 版历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [深色金属历史预览](../../../../../../demo/history.html?style=dark-metal)

## Q 版奇幻 · 棋赛奖励

| [城垛空宝匣](library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png) | [棋马徽章胜利杯](library/chibi-fantasy/chibi-knight-victory-trophy-v1.png) |
| --- | --- |
| ![三块城垛形匣盖与敞开的空内胆](library/chibi-fantasy/chibi-empty-rook-reliquary-v1.png) | ![双柄金杯与象牙白棋马浮雕](library/chibi-fantasy/chibi-knight-victory-trophy-v1.png) |
| 用于暂无可领取奖励。视角比预期更正，空内胆清晰。 | 用于胜利弹窗。两个杯柄的镂空处均可透出底色。 |

两张均为透明 PNG，请求 1024 × 1024，原图实测 1254 × 1254。按 alpha 大于 8 估算，空匣高约占画布的 79%，奖杯约占 68% 且偏下。两者均未完全落在画布中央 70% 的区域内。

### 在同一个弹窗里切换

以 96 × 96 像素的容器左上角为原点，等比显示整张原图。采用下表的摆放方式，两张图的可见主体高度均约为 64 像素，底边都接近 y=80。

| 素材 | 图片宽高 | 左上角 (x, y) | 原图可见范围 (左, 上, 右, 下) |
| --- | --- | --- | --- |
| 空宝匣 | 81 × 81 | (8, 6) | (210, 152, 1025, 1139) |
| 胜利杯 | 94 × 94 | (1, −2) | (188, 245, 1065, 1095) |

右、下坐标为不包含的边界。奖杯上移 2 像素时，容器可以裁去顶部透明余量。其他容器尺寸按比例换算。原图外围有极淡的低透明度像素，自动测量时建议使用上述阈值，保留原图的抗锯齿边缘。已在深色与奶油色背景检查 48、64 像素缩略图和 96 像素摆放效果，未测试微信小程序实机。

## 深色金属 · 固定对照

与 [12 月 28 日](../../28/20261228-043002/manifest.json) 同提示词哈希的原图并排查看。

| [组件板](benchmark/ui-kit-board.png) | [装备图集](benchmark/equipment-atlas.png) |
| --- | --- |
| ![组件板](benchmark/ui-kit-board.png) | ![八件装备](benchmark/equipment-atlas.png) |
| 操作按钮改为横排，背包新增三处数量。XP 标注 70.85%，填充宽度估算约 72.6%。建议由游戏数值控制实际进度。 | 双刃斧改为斜放。4 列 × 2 行等分，每格 384 × 512，主体均完整。斧刃距右侧约 26 像素，未达到 20% 留白。 |

本次使用 ChatGPT 内置图像工具 4 次，全部保留。工具未报告模型版本或随机种子。单次版式和姿态变化可能来自随机采样，无法据此判断模型升级。
