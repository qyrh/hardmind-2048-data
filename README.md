# hardmind-2048-data

「2048 终局」（HardMind）Android 应用的开局库多版本在线数据仓。

## 版本目录（`books.json`）

| 版本 | 名称 | 覆盖手数 | 局面条目 | 大小 | 文件 | 获取方式 |
| --- | --- | ---: | ---: | ---: | --- | --- |
| v1 | 标准版 | 20 | 64 | 2.3 KB | `opening-book-v1.json` | 随 APK 内置 |
| v2 | 进阶版 | 28 | 92 | 3.1 KB | `opening-book-v2.json` | 应用内「开局库」按需下载 |
| v3 | 扩展版 | 36 | 171 | 5.3 KB | `opening-book-v3.json` | 应用内「开局库」按需下载 |
| v4 | 旗舰版 | 48 | 266 | 8.0 KB | `opening-book-v4.json` | 应用内「开局库」按需下载 |

- 所有版本均由 HardMind 对手建模搜索（OMS，3000 节点/手预算）在 Hard-Game-2048 规则下生成；权重 `{snakeVal:0.5,snakeRatio:0.5,empty:16,smooth:3.5,merge:5,corner:40}`。
- v1 主线 20 手；v2 主线 28 手 + 偏离一手 64 条；v3 主线 36 手 + 偏离一手 85 条 + 偏离两手 50 条；v4 主线 48 手 + 偏离一手 114 条 + 偏离两手 104 条。

## 应用内下载地址（不可变标签 `@books-r2`）

```
https://cdn.jsdelivr.net/gh/qyrh/hardmind-2048-data@books-r2/opening-book-v2.json
https://cdn.jsdelivr.net/gh/qyrh/hardmind-2048-data@books-r2/opening-book-v3.json
https://cdn.jsdelivr.net/gh/qyrh/hardmind-2048-data@books-r2/opening-book-v4.json
```

回退镜像：`https://fastly.jsdelivr.net/gh/qyrh/hardmind-2048-data@books-r2/<file>` 与
`https://raw.githubusercontent.com/qyrh/hardmind-2048-data/main/<file>`。

兼容旧入口：`opening-book.json` 始终指向最新版（当前为 v4），`opening-book-builtin.json` 对应内置 v1。

## 文件格式

`hm-opening-book`，`entries` 的键为 16 位十六进制盘面（每格为指数的十六进制，超过 15 记 `f`），值为 `[方向, 深度, 评分]`；方向 `0=上 1=下 2=左 3=右`。开局库只作用于最难出数模式（自然出数模式不使用）。
