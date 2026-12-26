# Arena UI · 2026 年 12 月 27 日

[生成清单与提示词](manifest.json) · [Drive 分风格原图](https://drive.google.com/drive/folders/1bHuRSmmhOEXVswc5Al_aE6miQ86e29Pk) · [Q 版历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [深色金属历史预览](../../../../../../demo/history.html?style=dark-metal)

## Q 版奇幻 · 战役选关背景

| 沙丘风琴竞技场 | 幽林水轮竞技场 |
| --- | --- |
| [![夕照下的五管风琴与沙岩擂台](library/chibi-fantasy/chibi-dune-wind-organ-arena-v1.png)](library/chibi-fantasy/chibi-dune-wind-organ-arena-v1.png) | [![林间水轮、金灯与圆形石台](library/chibi-fantasy/chibi-woodland-waterwheel-arena-v1.png)](library/chibi-fantasy/chibi-woodland-waterwheel-arena-v1.png) |
| 风琴和挂铃在右侧，石阶部分埋进沙里。 | 石台伸入左半幅，水轮下部被支架遮挡。 |

两张图均为 1536 × 1024 不透明 PNG。关卡名和说明可共用一套排版，运行时再叠文字。

- **16∶9 横幅**　居中取原图的 `x=0, y=80, w=1536, h=864`。预览中两个地标和台阶都完整入画，水轮前的台阶离底边很近。
- **共用文字区**　以原图左上角为原点，取 `x=96, y=240, w=480, h=464`。换算到 16∶9 裁图后，纵坐标改为 160。若等比缩至 384 × 216，文字区对应 `x=24, y=40, w=120, h=116`。
- **文字颜色**　用奶油白 `#fff7e7` 时，建议区域内的最低对比度在沙丘图约为 6.62∶1，在幽林图约为 6.71∶1。若右边界扩到原图 x=672，幽林石沿局部会降到 1.38∶1。数值来自原图逐像素相对亮度，未验证微信小程序实机字体与缩放效果。

## 深色金属 · 固定对照

与 [12 月 26 日同提示词样本](../../26/20261226-043428/manifest.json) 并排查看后记录了以下变化。

| [组件板](benchmark/ui-kit-board.png) | [装备图集](benchmark/equipment-atlas.png) |
| --- | --- |
| ![组件板](benchmark/ui-kit-board.png) | ![装备图集](benchmark/equipment-atlas.png) |
| 三个操作从纵排改为横排，八格背包移至左下方。主要文字清楚，底部控件在小尺寸下偏密。 | 双刃斧改为直立，头盔朝向改变。按 4 列 × 2 行等分，每格 384 × 512，八件主体均未被切断。 |

装备图集的卷轴左侧约余 28 像素，未达到 20% 留白。背景略有色差，建议带底切片。组件板仅供视觉参考。

本批按北京时间完成 4 次调用并保留全部原图。工具未报告模型版本和随机种子。单次版式与姿态差异可能来自随机采样，无法据此判断模型升级。
