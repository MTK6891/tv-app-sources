# tv-app 源仓库（测试源）

本仓库是电视 App 的源配置仓库，**只保存源地址、过滤词表与规则目录结构**，不内置、不托管任何影视内容。
当前内容仅用于开发阶段的功能测试。

## 目录

- `manifest.json`：总清单（版本、更新时间、直播/点播/过滤词/规则路径、直播分组规则）
- `sources/live.json`：直播订阅（M3U/TXT）
- `sources/vod.json`：点播源（多仓/单仓/CMS）
- `filters/adult.txt`：成人内容静默过滤词
- `filters/gambling.txt`：博彩广告过滤词
- `filters/shopping.txt`：购物台/广告台过滤词
- `filters/music.txt`：音乐/戏曲类过滤词
- `rules/`：网站采集规则目录（默认空），以及热门榜规则 `rankings.json`

## 当前测试源（2026-12-31 实测）

| 类型 | 名称 | 地址 | 实测结果 |
| --- | --- | --- | --- |
| 点播多仓 | duo.json | https://cyuan.netlify.app/tvbox/duo.json | HTTP 200，58 条子源；多数子源线路不稳定 |
| 点播单仓 | m.json | https://raw.liucn.cc/box/m.json | HTTP 200，含 type=1 与 type=3 站点 |
| 直播 | iptv-org 中国频道 | https://iptv-org.github.io/iptv/countries/cn.m3u | HTTP 200，标准 M3U |

## 过滤规则

App 在加载源与直播频道时，按 `filters/` 下的词表做静默过滤：命中即整条丢弃，不提示；过滤词表随仓库更新。
