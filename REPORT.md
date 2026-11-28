# 书源合集去重报告

生成时间:2026-11-28 | 去重标准:按 bookSourceUrl(订阅按 sourceUrl,TTS 按名称+URL)
同一来源保留:启用 > 注释全 > 分组多 > 更新新

| 分类 | 收集条数 | 去重后 | 丢弃重复 | 产出文件 | 大小 |
|---|---|---|---|---|---|
| 文字 | 83421 | 15863 | 67558 | 书源合集-去重.json | 69.7MB |
| 漫画(修正后) | 283 | 503 | -220 | 漫画源合集-去重.json | 1.4MB |
| 听书(修正后) | 682 | 462 | 220 | 听书源合集-去重.json | 6.0MB |
| TTS | 522 | 505 | 17 | TTS朗读源合集-去重.json | 0.2MB |
| 订阅 | 4298 | 2834 | 1464 | 订阅源合集-去重.json | 6.9MB |

## 各仓库贡献明细

| 仓库 | 文字 | 漫画 | 听书 | TTS | 订阅 | 被保留条数 |
|---|---|---|---|---|---|---|
| AlterGu__shuyuan | 3 | 0 | 0 | 0 | 0 | 1 |
| DowneyRem__PixivSource | 10 | 0 | 1 | 0 | 31 | 15 |
| E-TVer__shuyuan | 91 | 0 | 0 | 0 | 1 | 20 |
| JensWang2023__legado-booksource | 2 | 0 | 0 | 0 | 0 | 1 |
| Liunian06__Legado_BookSource | 14204 | 288 | 407 | 0 | 0 | 1834 |
| Luoyacheng__yuedu | 6 | 1 | 2 | 1 | 9 | 12 |
| Venus521__book-comic-sources | 48 | 0 | 20 | 0 | 0 | 8 |
| Yanguan619__6ZiF6K-7 | 1 | 0 | 0 | 0 | 0 | 1 |
| ZGQ-inc__source_repo | 26934 | 468 | 778 | 437 | 2904 | 13568 |
| chillingfir__BookSourceForLegado | 1 | 0 | 0 | 0 | 0 | 1 |
| cjj200011222__legado-booksource | 100 | 0 | 0 | 0 | 0 | 35 |
| farfarfun-read__funread-cache | 8517 | 117 | 409 | 0 | 1309 | 1908 |
| lin686__legado-comic-sources | 206 | 0 | 0 | 0 | 0 | 61 |
| ll1791__YueDu-ShuYuan | 2984 | 6 | 7 | 0 | 0 | 85 |
| mcc2767544656-arch__legado-booksources | 2 | 0 | 0 | 0 | 0 | 2 |
| rektpartyaftermath__Legado-booksource-collection | 36 | 0 | 0 | 0 | 0 | 16 |
| shidahuilang__shuyuan-bak | 25620 | 267 | 162 | 0 | 1 | 2035 |
| tickmao__Novel | 4535 | 24 | 6 | 84 | 0 | 453 |
| wanghaosjtu__booksrc | 120 | 1 | 0 | 0 | 43 | 110 |
| wxwmyy__legado-booksources | 1 | 0 | 0 | 0 | 0 | 1 |

## 备注

- shidahuilang/shuyuan-bak 仓库含 Windows 无法处理的文件名,部分文件解压跳过,统计为实际可用部分
- ljun223/legado-booksource 下载失败未纳入
- lin686/legado-comic-sources 实测以 bookSourceUrl 格式存储(归入文字书源类)
- xswlsbhhh/venera-comic-sources 为 Venera 格式改写源,若与 legado 格式不符会在导入时无效
- 各合集 JSON 已按 分组/名称 排序,可直接在阅读App「书源管理 -> 导入本地/网络」使用

- 质量修正:部分上游书源把 bookSourceType 标错(音乐源标为漫画、漫画源标为听书),已按名称关键词重分类;所有名称/分组已去首尾空白;TTS 剔除无 url 条目

## 第二轮补充(2026-11-28,用户点名 liufuyou/read 后重新扩大搜索)

新增 10 个仓库:liufuyou/read、XIU2/Yuedu、aoaostar/legado、jiwangyihao/source-j-legado、luanmuc/legado-book-sources、scaryburial/legado-book-sources、GEd520/legado-sources、wdfxpian/legado-shuyuan、qingl3705-sketch/shuyuan、ACG-Q/legado-rules

- 文字书源:15863 -> 16411(新增唯一 548,本轮收集 114644)
- 漫画源:503 -> 895(新增唯一 175,本轮收集 2205,含重分类交换)
- 听书源:462 -> 666(新增唯一 421,本轮收集 4920,含重分类交换)
- TTS 朗读源:503 -> 547(新增唯一 45,本轮收集 281)
- 订阅源:2834 -> 2835(新增唯一 1,本轮收集 3)
- scaryburial 仓库含 751MB(APK 等大文件),仅取其中 JSON;qingl3705-sketch、ACG-Q 未含 legado 格式源,未贡献条目
