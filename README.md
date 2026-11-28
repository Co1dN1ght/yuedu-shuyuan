# yuedu-shuyuan

个人自用的「阅读 3.0 / Legado」书源合集仓库。由本机自动化管线定期重新聚合 GitHub 公开书源仓库、验证格式、按 `bookSourceUrl` 去重后生成。

> ⚠️ 仅供个人本地学习研究使用。本项目不存储任何书籍内容,仅收录指向第三方网站的解析规则;规则全部来源于公开社区仓库,如有侵权请联系删除。

## 文件与导入直链

在阅读 App「书源管理 → 网络导入」粘贴对应链接(订阅页同样适用,一键刷新):

| 文件 | 内容 | 条数 | 导入直链 |
|---|---|---|---|
| `jingxuan-top600.json` | **精选书源(日常搜索用)** | 600 | https://cdn.jsdelivr.net/gh/Co1dN1ght/yuedu-shuyuan@main/jingxuan-top600.json |
| `manhua.json` | 漫画源 | 895 | https://cdn.jsdelivr.net/gh/Co1dN1ght/yuedu-shuyuan@main/manhua.json |
| `tingshu.json` | 听书源 | 666 | https://cdn.jsdelivr.net/gh/Co1dN1ght/yuedu-shuyuan@main/tingshu.json |
| `tts.json` | HTTP TTS 朗读源 | 547 | https://cdn.jsdelivr.net/gh/Co1dN1ght/yuedu-shuyuan@main/tts.json |
| `dingyue.json` | RSS 订阅源 | 2,835 | https://cdn.jsdelivr.net/gh/Co1dN1ght/yuedu-shuyuan@main/dingyue.json |
| `shuyuan.json` | 文字书源全量(74MB,走 Release) | 16,411 | https://github.com/Co1dN1ght/yuedu-shuyuan/releases/latest/download/shuyuan.json |

> 全量 `shuyuan.json` 超过 jsDelivr 的仓库 50MB / 单文件 20MB 限制,因此通过 GitHub Release 分发;`releases/latest/download/` 直链永远指向最新版,无需改链接。

## 更新机制

- 本机一键脚本(`更新书源.bat`)重新聚合 43 个上游公开仓库并去重,推送到本仓库并同步更新 Release 资产
- jsDelivr 对 `@main` 分支链接有约 12 小时缓存;Release 资产即时生效

## 直链异常兜底

- jsDelivr 偶发 403(缓存过期恰逢 GitHub 仓库体积重算),属临时状态,数小时内自愈
- 期间可用 raw 直链兜底:`https://raw.githubusercontent.com/Co1dN1ght/yuedu-shuyuan/main/<文件名>`
- Release 大文件不受此影响

## 主要来源致谢

[tickmao/Novel](https://github.com/tickmao/Novel) · [ZGQ-inc/source](https://github.com/ZGQ-inc/source) · [shidahuilang/shuyuan-bak](https://github.com/shidahuilang/shuyuan-bak) · [Luoyacheng/yuedu](https://github.com/Luoyacheng/yuedu) · [jiwangyihao/source-j-legado](https://github.com/jiwangyihao/source-j-legado) · [liufuyou/read](https://github.com/liufuyou/read) · [XIU2/Yuedu](https://github.com/XIU2/Yuedu) · [aoaostar/legado](https://github.com/aoaostar/legado) · [scaryburial/legado-book-sources](https://github.com/scaryburial/legado-book-sources) 等 43 个仓库,完整清单见 REPORT.md
