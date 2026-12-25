# 2026-12-25 抓取说明

- 时间: 2026/12/25 08:01:52 CST
- 入口命令: `/Users/wei/.nvm/versions/node/v24.22.0/bin/newsnow`
- 裸命令结果: 返回 CLI 用法说明，不直接输出新闻。
- `newsnow list --json --pretty` 结果: 共识别 66 个 source。
- 本轮结果: 34 个成功返回、7 个空结果、14 个非零失败、10 个超时、0 个无效 JSON、1 个缺环境变量跳过。
- 抓取方式: 6 路并发，同站源串行（如 `bilibili*`、`linuxdo*`）。
- 本轮变化: 与 2026-12-24 相比，成功源减少 3 个；恢复可用：`sspai`；转为缺失：`github`、`github-trending-today`、`nowcoder`、`steam`。

## 成功返回的 source

- 综合/资讯: `baidu`、`zhihu`、`weibo`、`tencent-hot`、`toutiao`、`thepaper`、`ifeng`、`cankaoxiaoxi`、`sputniknewscn`
- 财经/产业: `36kr`、`36kr-quick`、`36kr-renqi`、`cls-depth`、`cls-hot`、`gelonghui`、`jin10`
- 科技/开发者: `ithome`、`juejin`、`sspai`
- 平台/社区热度: `bilibili`、`bilibili-hot-search`、`bilibili-hot-video`、`chongbuluo`、`chongbuluo-hot`、`chongbuluo-latest`、`coolapk`、`douban`、`douyin`、`hupu`、`iqiyi-hot-ranklist`、`kuaishou`、`qqvideo-tv-hotsearch`、`smzdm`、`tieba`

## 返回空结果的 source

- `ghxi`
- `freebuf`
- `fastbull-express`
- `fastbull`
- `fastbull-news`
- `pcbeta-windows`
- `pcbeta-windows11`

## 失败或超时的 source

- `bilibili-ranking`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"bilibili-ranking\": Bilibili ranking API returned unexpected response: {\"code\":-352,\"message\":\"-352\",\"ttl\":1}","code":"FETCH_ERROR"}
- `cls`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"cls\": [GET] \"https://www.cls.cn/nodeapi/updateTelegraphList?appName=CailianpressWeb&os=web&sv=7.7.5&sign=9c11221af4f6b47b253098a8b9957b8f\": 404 Not Found","code":"FETCH_ERROR"}
- `cls-telegraph`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"cls-telegraph\": [GET] \"https://www.cls.cn/nodeapi/updateTelegraphList?appName=CailianpressWeb&os=web&sv=7.7.5&sign=9c11221af4f6b47b253098a8b9957b8f\": 404 Not Found","code":"FETCH_ERROR"}
- `hackernews`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"hackernews\": [GET] \"https://news.ycombinator.com\": <no response> ECONNREFUSED: Unable to connect. Is the computer able to access the url?","code"...
- `kaopu`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"kaopu\": [GET] \"https://kaopustorage.blob.core.windows.net/news-prod/news_list_hans_0.json\": 409 Public access is not permitted on this storage ac...
- `mktnews`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"mktnews\": [GET] \"https://api.mktnews.net/api/flash?type=0&limit=50\": <no response> ECONNRESET: The socket connection was closed unexpectedly. For...
- `mktnews-flash`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"mktnews-flash\": [GET] \"https://api.mktnews.net/api/flash?type=0&limit=50\": <no response> ECONNRESET: The socket connection was closed unexpectedl...
- `nowcoder`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"nowcoder\": [GET] \"https://gw-c.nowcoder.com/api/sparta/hot-search/top-hot-pc?size=20&_=1798156867027&t=\": 504 Gateway Timeout","code":"FETCH_ERROR"}
- `solidot`
  - 状态: `timeout`
  - 信息: Timed out after 10000ms
- `github`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `github-trending-today`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `linuxdo`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `linuxdo-hot`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `wallstreetcn`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"wallstreetcn\": [GET] \"https://api-one.wallstcn.com/apiv1/content/lives?channel=global-channel&limit=30\": <no response> getaddrinfo ENOTFOUND api-...
- `wallstreetcn-hot`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"wallstreetcn-hot\": [GET] \"https://api-one.wallstcn.com/apiv1/content/articles/hot?period=all\": <no response> getaddrinfo ENOTFOUND api-one.wallst...
- `wallstreetcn-news`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"wallstreetcn-news\": [GET] \"https://api-one.wallstcn.com/apiv1/content/information-flow?channel=global-channel&accept=article&limit=30\": <no respo...
- `wallstreetcn-quick`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"wallstreetcn-quick\": [GET] \"https://api-one.wallstcn.com/apiv1/content/lives?channel=global-channel&limit=30\": <no response> getaddrinfo ENOTFOUN...
- `xueqiu`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"xueqiu\": [GET] \"https://stock.xueqiu.com/v5/stock/hot_stock/list.json?size=30&_type=10&type=10\": 400 ","code":"FETCH_ERROR"}
- `linuxdo-latest`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `xueqiu-hotstock`
  - 状态: `nonzero`
  - 信息: {"error":"Fetch failed for \"xueqiu-hotstock\": [GET] \"https://stock.xueqiu.com/v5/stock/hot_stock/list.json?size=30&_type=10&type=10\": 400 ","code":"FETCH_ERROR"}
- `steam`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `v2ex`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `v2ex-share`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms
- `zaobao`
  - 状态: `timeout`
  - 信息: Timed out after 15000ms

## 缺环境变量跳过的 source

- `producthunt`: 缺少环境变量: PRODUCTHUNT_API_TOKEN

## 重试与补救

- 直接按单个 source 执行 `newsnow <source> --limit 5 --json --pretty`，保持“单源失败跳过、不阻塞全量轮询”的策略。
- 对 `hackernews`、`kaopu`、`mktnews`、`mktnews-flash`、`github`、`github-trending-today`、`linuxdo`、`linuxdo-hot`、`linuxdo-latest`、`steam`、`v2ex`、`v2ex-share`、`zaobao` 做了第二轮窄重试，单源超时上调到 15 秒。
- 本轮继续保持“失败跳过、不阻塞成稿”的策略，没有因为个别 source 失败而收缩成少量固定来源。
- 详细结果见 `/Volumes/zhitai/code/github/wei_note/50_资源/Newsletters/2026-12/原始数据/2026-12-25_newsnow-summary.json`。
