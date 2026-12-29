# 猫咪棋室 · 大厅、匹配与结算

[打开离线演示](index.html) · [坐标与素材目录](layout.json) · [原始提示词与检查记录](manifest.json)

解压后打开 `index.html`。桌面端可并排浏览三个界面，点选任意画面进入交互。手机宽度下默认进入单屏。选择 3、5 或 10 分钟后点「快速匹配」，可在 4 秒内取消，配对完成后点「查看结算」。可切换胜利、和棋和惜败，或点「查看原画」检查留白。计时、对手、回合与奖励均为本地示例，演示不调用网络服务。

| 奶糖棋屋 · 大厅 | 月光鱼池 · 匹配 |
| --- | --- |
| ![奶糖棋屋](library/chibi-fantasy/chibi-chess-cat-sunroom-v1.png) | ![月光鱼池](library/chibi-fantasy/chibi-chess-cat-moon-search-v1.png) |
| 双猫结算弹窗 | 按钮与奖励 |
| ![双猫结算](library/chibi-fantasy/chibi-chess-cat-result-panel-v1.png) | ![控件图集](library/chibi-fantasy/chibi-chess-cat-action-rewards-v1.png) |

## 游戏内取用

- `home` 与 `match` 是 1024 × 1536 竖版场景，建议按 2∶3 保留画面。标题、时长、计时和操作按钮独立叠加。图中的透视棋盘仅作场景装饰。
- `modal` 为 1254 × 1254 透明外框，标题放在可可色缎带，数据和操作放在奶油色主体。三种结果共用同一弹窗。`titleBox`、`actionBox` 和 `bodyBox` 提供按原图宽高归一化的建议区域。
- `buttons.gold`、`buttons.teal`、`buttons.cream` 是三种无字底板，`rewards.coin`、`rewards.star`、`rewards.medal` 是三枚奖励图标。它们共用同一张 1536 × 1024 透明图集。左右两列宽度差别很大，不能等分取图。

各矩形按左上角 x、y、宽、高排列。`frame` 是相对图集左上角的像素值，保留 8 像素余量。`source` 是相对坐标文件的路径。可按路径缓存图片，重复使用同一张图集。

```js
// item 取自 layout.buttons 或 layout.rewards，image 是已加载的图集。
function drawSprite(ctx, image, item, left, top, width) {
  const [, , sw, sh] = item.frame
  ctx.drawImage(image, ...item.frame, left, top, width, width * sh / sw)
}
```

2026 年 12 月 29 日手动追加。4 张原图来自 ChatGPT 内置图像工具，未改写 PNG，工具没有报告实际模型版本或随机种子。两个场景不透明，另外两张带透明通道，弹窗靠近画布边缘，外部有极淡像素。浏览器演示不代表微信小程序实机测试。
