# 2026-12-14 每日素材

内置图像工具4次调用成功4张，按实际北京时间归档。原始字节保留，无重抽、修图或缩放。

| 风格 | 原图 | 实际尺寸 | 用途 |
| --- | --- | --- | --- |
| 深色金属 | [组件板](benchmark/ui-kit-board.png) | 1536×1024 | 固定UI对照 |
| 深色金属 | [装备图集](benchmark/equipment-atlas.png) | 1536×1024 | 固定8件装备 |
| Q版奇幻 | [赤棕辫守望者](library/chibi-fantasy/chibi-auburn-warden-portrait-v1.png) | 1254×1254 | 角色头像 |
| Q版奇幻 | [光额炼金师](library/chibi-fantasy/chibi-bald-alchemist-portrait-v1.png) | 1254×1254 | 角色头像 |

两张头像请求1024×1024，实际均为1254×1254，未调整原图掩盖尺寸偏差。已检查解码、尺寸、alpha、头饰完整性与用途风格。头像头、脸、发辫和护目镜无裁切，肩甲/上胸允许底部自然裁切。顶部轮廓阈值结合目视估算：守望者约13.72%留白，炼金师约7.34%，后者未达12%要求。守望者发辫偏长、头盔脊较高；炼金师兜帽仍遮住部分头顶。奶油背景有轻微纹理渐变。尚未验收圆形头像裁切、缩小辨识或小程序接入。

固定题目与12月13日最近同提示词哈希输出并排比较：UI由42级Valkyrie改48级VALERIA、属性面板变两列、控件移到底部，部分控件无用途标签；装备纹饰、金属光泽与斧角度变化。装备仍8件完整，但20%格内留白不足、背景非严格纯色。原文提示词、时间、哈希与逐图观察见[manifest.json](manifest.json)。模型unreported、种子null；本次不是训练，随机差异可能影响结果，单次变化不能证明升级。

本次只改素材和数据，检查HTTP原图、索引及未改动历史页风格分区逻辑，未运行页面代码回归。实际Drive同步另记assets/drive/sync-index.json。

[历史预览](../../../../../../demo/history.html?style=chibi-fantasy) · [当日Drive原图与提示词](https://drive.google.com/drive/folders/1j9OrBJvS-kVEKW-l8TuosbpR0U6V8jUV)
