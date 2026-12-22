# hardmind-2048-data

「2048 终局」（HardMind）Android 应用的开局库在线数据源。

- `opening-book.json`：最新版 **扩展版 v3**（171 个局面，覆盖前 36 手；主线 36 + 偏离一手应手 85 + 偏离两手应手 50）。
- `opening-book-builtin.json`：随安装包内置的 **标准版 v1**（64 个局面，覆盖前 20 手；主线 20 + 偏离一手应手 44）。

两版主线均由 HardMind 对手建模搜索（OMS）在 3000 节点/手预算下生成；应用「开局库 → 下载最新开局库」会按顺序尝试以下地址：

```
https://cdn.jsdelivr.net/gh/qyrh/hardmind-2048-data@book-v3/opening-book.json
https://fastly.jsdelivr.net/gh/qyrh/hardmind-2048-data@book-v3/opening-book.json
https://raw.githubusercontent.com/qyrh/hardmind-2048-data/main/opening-book.json
```

格式：`hm-opening-book`，`entries` 的键为 16 位十六进制盘面（每格为指数的十六进制，超过 15 记 f），值为 `[方向, 深度, 评分]`；方向 0=上 1=下 2=左 3=右。

在标准档（3000 节点/手）+ 任一版本开局库下，无头模拟复现：**最大 8192 / 121,688 分 / 4439 步**。

注：应用优先使用不可变标签 `@book-v3`，避免 CDN 的分支缓存返回旧版本；`main` 分支始终保留最新版。
