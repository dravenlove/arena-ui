# 猫咪国际象棋 · Q 版奇幻

[打开离线图鉴](index.html) · [棋子取图坐标](layout.json) · [生成提示词与检查记录](manifest.json)

解压后双击 `index.html`，可查看标准开局，翻转棋盘，切换枫糖、苔绿、暮蓝三种底色。点选棋子可查看对应的取图和摆放参数。页面只用于预览素材。请保留 `library/chibi-fantasy/` 与图鉴的相对位置。

四张透明 PNG 图集各含三枚棋子。奶油白方用 `w`，可可棕方用 `b`。按王 K、后 Q、象 B、马 N、车 R、兵 P 编码，一共 12 种，重复使用车、马、象和兵即可摆满 32 个开局棋位。

| 阵营 | 王、后、象 | 马、车、兵 |
| --- | --- | --- |
| 奶油白 | [![白方王后象](library/chibi-fantasy/chibi-chess-cat-ivory-royal-v1.png)](library/chibi-fantasy/chibi-chess-cat-ivory-royal-v1.png) | [![白方马车兵](library/chibi-fantasy/chibi-chess-cat-ivory-guard-v1.png)](library/chibi-fantasy/chibi-chess-cat-ivory-guard-v1.png) |
| 可可棕 | [![棕方王后象](library/chibi-fantasy/chibi-chess-cat-cocoa-royal-v1.png)](library/chibi-fantasy/chibi-chess-cat-cocoa-royal-v1.png) | [![棕方马车兵](library/chibi-fantasy/chibi-chess-cat-cocoa-guard-v1.png)](library/chibi-fantasy/chibi-chess-cat-cocoa-guard-v1.png) |

## 按坐标取图

读取 `layout.json` 中的 `items`。每枚棋子的 `source` 为相对文件路径，`frame` 表示图集取样区域，`dest` 表示在 96 × 96 棋格内的摆放位置。两组矩形均按左上角 x、y、宽、高排列。换棋格尺寸时仅缩放目标矩形。所有棋子的底边对齐到基准格内 y = 91 的位置。

```js
// image 是依据 item.source 已加载的图集，left 和 top 是棋格左上角。
function drawPiece(ctx, image, item, left, top, size) {
  const scale = size / 96
  const [x, y, w, h] = item.dest
  ctx.drawImage(image, ...item.frame,
    left + x * scale, top + y * scale, w * scale, h * scale)
}
```

**马的鬃毛越过三等分线。** 白马和棕马分别超出 24 和 26 像素。四张图均按各自实际轮廓测量，取样区在 alpha 大于 8 的主体周围保留 8 像素。深色棋子在小棋格内主要靠帽饰辨认。图鉴已在桌面 Chrome 的 320、390 和 1190 像素宽度下检查，未在微信小程序实机测试。

2026 年 12 月 29 日手动追加，归入 Q 版奇幻的界面参考。ChatGPT 内置图像工具生成，实际型号和随机种子未报告。保留四张 1536 × 1024 原图。白方是新设计，棕方使用相应白方图集作为改色参考。
