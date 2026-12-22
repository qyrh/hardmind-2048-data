# hardmind-2048-data

「2048 终局」Android 应用的开局库在线数据源。

- `opening-book.json`：最新版 HardMind 开局库（v2，118 个局面，覆盖前 24 手；由 HardMind 在 36,000 / 20,000 / 8,000 节点预算下搜索生成）。
- `opening-book-builtin.json`：随安装包内置的标准版（v1，51 个局面，覆盖前 16 手）。

应用内「开局库 → 下载最新开局库」会请求：

```
https://raw.githubusercontent.com/qyrh/hardmind-2048-data/main/opening-book.json
```

格式：`hm-opening-book`，`entries` 的键为 16 位十六进制盘面（每格为指数的十六进制，超过 15 记 f），值为 `[方向, 深度, 评分]`；方向 0=上 1=下 2=左 3=右。
