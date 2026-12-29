# 猫咪棋室 · 棋盘与对局 UI

[离线演示](index.html) · [棋盘与图集坐标](layout.json) · [原始提示词及检查记录](manifest.json)

下载[完整离线包](https://drive.google.com/drive/folders/1nuutVioYIzMXDHd9SylS-NYy5kO_22By)后先解压，打开 `index.html`。点选「奶糖棋屋」或「月光鱼池」切换主题。「空棋盘」可隐藏棋子。下方按钮可播放、暂停、重置、翻转或逐步查看意大利开局示例，也可以直接点击棋谱。共 6 回合、12 个半步，示例棋钟从 05:00 开始按步变化。页面只演示素材与棋谱回放。

| 奶糖棋屋 | 月光鱼池 |
| --- | --- |
| ![奶糖棋屋](library/chibi-fantasy/chibi-chess-cat-milk-board-v1.png) | ![月光鱼池](library/chibi-fantasy/chibi-chess-cat-moon-board-v1.png) |
| 猫耳、粉色肉垫、蜂蜜枫木 | 月牙、锦鲤、青瓷水波 |
| ![玩家名牌](library/chibi-fantasy/chibi-chess-cat-duel-plates-v1.png) | ![回放按键](library/chibi-fantasy/chibi-chess-cat-replay-keys-v1.png) |
| 玩家名牌和棋钟留白区域 | 六枚猫耳按钮 |

## 在棋盘界面中使用

读取 `layout.json`，所有 `source` 路径均从该文件所在目录开始解析。`frame` 表示原图像素坐标，按左上角 x、y、宽、高排列。建议每张图片只加载一次，在各个棋位和操作按钮间复用。

- `boards` 每款棋盘有 9 个横坐标和 9 个纵坐标，均为原图像素。8 × 8 的棋区不含装饰边框，各格宽高略有不同。白方视角第 0 行第 0 列是 a8。黑方视角同时反转行列索引。
- `players.w` 和 `players.b` 分别对应白方与棕方名牌。`nameBox` 和 `timeBox` 是相对取图矩形的比例坐标。先绘制名牌，再用指定颜色居中绘制昵称和棋钟。长昵称需缩小字号或截断。
- `controls` 给出 previous、play、next、reset、pause、flip 的矩形。播放和暂停使用同一按钮位，按状态换图。六个键均为奶油色底。
- `pieces` 沿用上一批 12 种猫咪棋子。`dest` 按 96 × 96 的基准格定义，实际显示时用格子短边等比缩放并居中。马的鬃毛超过三等分线，取图请使用各自的 `frame`。

```js
// 棋盘左上角在 (left, top)，显示边长为 side，行列均从 0 开始。
function cellCenter(board, row, col, left, top, side) {
  const { frame: [x, y, width, height], gridX, gridY } = board
  return [
    left + ((gridX[col] + gridX[col + 1]) / 2 - x) * side / width,
    top + ((gridY[row] + gridY[row + 1]) / 2 - y) * side / height
  ]
}
```

## 文件与验证

本次用 ChatGPT 内置图像工具手动生成 4 张透明 PNG 原图。棋盘实际为 1254 × 1254，名牌与按键图集为 1536 × 1024。模型版本和随机种子未报告。原始 PNG 的外缘可能有极低透明度像素。按 alpha 大于 8 的主体轮廓为名牌和按键各预留 8 像素。

仓库版从相邻的 `20261229-101953-chess-cats` 批次读取棋子。完整离线包将四张棋子原图一起放在 `pieces/`，并调整包内相对路径。各批次图片和生成清单保持原样。历史批次归档仅含各自新增素材。

已在 Chrome 离线模式下检查 320、390 和 1200 像素宽度，尚未在微信小程序中实机验证。
