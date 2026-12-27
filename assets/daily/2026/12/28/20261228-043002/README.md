# Arena UI · 2026 年 12 月 28 日

[生成清单与提示词](manifest.json) · [Drive 原图](https://drive.google.com/drive/folders/1yo7aRx2u1lMFbGmkQP0c75sVnJraytr3) · [Q 版历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [深色金属历史预览](../../../../../../demo/history.html?style=dark-metal)

## Q 版奇幻 · 对战头像

| [穿山甲重甲守望者](library/chibi-fantasy/chibi-pangolin-warden-portrait-v1.png) | [树蛙炼金师](library/chibi-fantasy/chibi-tree-frog-alchemist-portrait-v1.png) |
| --- | --- |
| ![朝右的穿山甲，银色叠甲与金色盾扣](library/chibi-fantasy/chibi-pangolin-warden-portrait-v1.png) | ![朝左的树蛙，佩戴护目镜和琥珀药瓶](library/chibi-fantasy/chibi-tree-frog-alchemist-portrait-v1.png) |
| 建议放在对战卡左侧。盔顶距上边约 10 像素。 | 建议放在对战卡右侧。镜框距上边约 20 像素。画面左眼瞳孔竖向、右眼横向，请在采用前复核。 |

两张均为不透明的奶油色底 PNG。请求尺寸为 1024 × 1024，工具返回 1254 × 1254。保留原始尺寸与颜色。

### 圆形头像的摆放

直接铺满再裁圆，盔顶和护目镜外缘会被削去一小段。可将图片等比缩到框宽的 **94%**，底部居中，框内背景用 `#fff7e7`。边框放在头像外侧，给下方的药瓶留出空间。

| 圆框直径 | 方图显示尺寸 | 距左 | 距顶 |
| --- | --- | --- | --- |
| 48 px | 46 × 46 px | 1 px | 2 px |
| 64 px | 60 × 60 px | 2 px | 4 px |

以上为按左右对称留白取整的本地预览尺寸。两档预览里眼睛、长吻、盾扣和药瓶均可辨，未在微信小程序实机上验证。

## 深色金属 · 固定对照

两项都与 [12 月 27 日](../../27/20261227-043135/manifest.json) 相同提示词哈希的原图并排查看。

| [组件板](benchmark/ui-kit-board.png) | [装备图集](benchmark/equipment-atlas.png) |
| --- | --- |
| ![组件板](benchmark/ui-kit-board.png) | ![八件装备](benchmark/equipment-atlas.png) |
| 三个动作按钮从横排变为竖排。XP 文字是 78,420 / 100,000，中心行估算填充约 81.6%，建议用真实数值绘制进度。 | 头盔朝向改变，盾牌增加卷纹。按 4 列 × 2 行等分，每格 384 × 512，切线均未穿过主体。卷轴左侧仅余约 24 像素，未达到 20% 留白。 |

图集背景有轻微色差，建议带底切片。本次共调用 ChatGPT 内置图像工具 4 次，全部保留。工具未报告模型版本或随机种子。单次构图与细节变化可能来自随机采样，不能用来判断模型升级。
