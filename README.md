<div align="center">
  <a href="https://github.com/clashke/Clash" title="Clash 常见问题与排障手册">
  <img width="150" height="150" alt="Clash" src="https://github.com/user-attachments/assets/488a36a5-cddf-4881-8bf0-d7d952bda07e" />
  </a>
  <h1>Clash 常见问题与排障手册 (2026年11月更新)</h1>
  <p>
    <b>先 FAQ 再排查流程，附维护中客户端入口</b>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Update-2026.11-brightgreen.svg" alt="Update">
    <img src="https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20iOS%20%7C%20Android%20%7C%20Linux-blue.svg" alt="Platform">
    <img src="https://img.shields.io/badge/Ecosystem-Clash%20%7C%20Mihomo%20%7C%20Sing--box%20%7C%20Xray-orange.svg" alt="Ecosystem">
  </p>
</div>

如果你觉得这个项目对你有帮助，欢迎点右上角的**Star**⭐ 支持一下！

[代理雷达](https://github.com/guiforcores/dailileida)：每日追踪 mihomo、sing-box、Xray、V2Ray、Clash 及自研内核的代理客户端：开源项目看 GitHub Star，商店应用看美区 App Store / Google Play 评分数。

[节点雷达](https://jiedianleida.com/)：排障前先排除「节点本身不可用」——免费 Clash / V2Ray / SS / Trojan 日更测速与存活对照。

本页按 **Clash 常见问题与排障手册** 整理：**常见问题优先**，再落到故障排查与客户端索引；教程以 [clashke.com](https://clashke.com/) 为准。日期格式请保持 `YYYY年M月更新` 与 `Update-YYYY.MM`。

---

## 先看这些常见问题

<details>
<summary><b>1. 「Clash」到底指什么？为什么下载页名字都不一样？</b></summary>

历史上有多套同名或近名客户端。当前公开维护的主流是 **Mihomo / Meta 系** 图形前端，以及部分多内核客户端。本仓按「仍在维护 / 已停更」分列，避免把备份仓库当成新版官网。汇总入口：[clash-releases](https://clashke.com/clash-releases/)
</details>

<details>
<summary><b>2. Windows 该下哪个？</b></summary>

优先：**Clash Verge Rev**、**Clash Party**、**FlClash**、**Clash Nyanpasu**。需要多端统一时可看 **Clash Mi**、**Hiddify**。不要默认去找已停更的 Clash for Windows，除非你明确只要旧备份对照。
</details>

<details>
<summary><b>3. macOS 该下哪个？</b></summary>

菜单栏轻量：**ClashX Meta**。桌面功能更全：**Clash Verge Rev / Party / FlClash / Nyanpasu**。旧版 ClashX 已停更，仅作备份。
</details>

<details>
<summary><b>4. Android / iOS 呢？</b></summary>

Android：优先 **Clash Meta for Android**、**FlClash**、**Clash Mi**。iOS：可选 **Clash Mi**、**Hiddify**（以各自商店 / Releases 说明为准）。旧版 Clash for Android 已停更。
</details>

<details>
<summary><b>5. 订阅导入后没有节点 / 测速全红怎么办？</b></summary>

按顺序排查：① 订阅链接是否过期或被复制截断；② 客户端是否选对配置文件；③ 系统时间是否准确；④ 是否仍指向已删除的旧配置。仍不行再换节点服务商或换客户端试一次。节点索引见下文「节点与机场」。
</details>

<details>
<summary><b>6. 系统代理开了但浏览器仍直连？</b></summary>

确认客户端已设为系统代理或 TUN；浏览器扩展是否强制直连；公司/校园网是否另有代理策略。macOS 还要看是否授权了网络扩展 / VPN 配置。
</details>

<details>
<summary><b>7. 标题里的「2026年11月更新」是客户端发版日吗？</b></summary>

不是。那是本 README 的维护月份，和各仓库 Releases 的 tag 日期无关。客户端版本以各自 GitHub Releases 页面为准。
</details>

<details>
<summary><b>8. 为什么有人推荐 A，有人推荐 B？</b></summary>

平台、内核、界面习惯不同。本页不替你锁定唯一答案：先读 FAQ，再用下方「故障排查」缩小范围，最后进 Releases。
</details>

---

## 故障排查流

遇到问题时按这条线往下走，不必一次读完全文。

### A. 装不上 / 打不开

| 现象 | 优先处理 | 参考客户端 |
|:-----|:---------|:-----------|
| Windows 提示损坏或无法运行 | 只从官方 Releases 下对应架构安装包；关掉「从陌生来源拦截」后再试 | [Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev/releases) · [Party](https://github.com/mihomo-party-org/clash-party/releases) |
| macOS 打不开 / 移到废纸篓 | 系统设置里允许来自已识别开发者；必要时清隔离属性后重开 | [ClashX Meta](https://github.com/MetaCubeX/ClashX.Meta/releases) · [FlClash](https://github.com/chen08209/FlClash/releases) |
| Android 安装被拦 | 允许未知来源；优先 APK 签名与仓库说明一致的构建 | [Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) |
| 启动闪退 | 升级到最新 Release；清旧配置目录后再导入订阅 | 各客户端 Issues / Releases notes |

教程入口：[clash-verge](https://clashke.com/clash-verge/) · [clash-party](https://clashke.com/clash-party/) · [clashx-meta](https://clashke.com/clashx-meta/) · [meta-android](https://clashke.com/clash-meta-for-android/)

### B. 能开，但连不上

1. 看客户端日志里是 DNS、TLS 还是超时。
2. 换一个同订阅下的节点；仍全红 → 订阅本身或上游问题。
3. 关 TUN 改系统代理（或反过来）对比一次。
4. 换一台设备 / 换一个客户端验证是不是本机环境问题。

多内核对照可看：[hiddify](https://clashke.com/hiddify/) · [clash-mi](https://clashke.com/clash-mi/)

### C. 能连，但慢或不稳定

- 避开晚高峰拥塞线路；换邻近地区节点。
- 规则模式 vs 全局：先规则，排除国内站被误走代理。
- 旧客户端（CFW / 原版 Verge / ClashN）缺协议或安全更新时，迁到仍在维护的前端。

### D. 不确定自己下对没有

回到「仍在维护」列表，只点绿色维护中的仓库；停更区仅作备份对照。总览页：[clash-releases](https://clashke.com/clash-releases/)

---

## 仍在维护的客户端

下列均有近期公开 Releases；下载以各仓库为准，教程指向 clashke.com。

| 客户端 | 平台 | 下载 | 教程 |
|:-------|:-----|:-----|:-----|
| Clash Verge Rev | Win / macOS / Linux | [Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) | [教程](https://clashke.com/clash-verge/) |
| Clash Party | Win / macOS / Linux | [Releases](https://github.com/mihomo-party-org/clash-party/releases) | [教程](https://clashke.com/clash-party/) |
| Clash Mi | Win / macOS / Linux / iOS / Android | [Releases](https://github.com/KaringX/clashmi/releases) | [教程](https://clashke.com/clash-mi/) |
| ClashX Meta | macOS | [Releases](https://github.com/MetaCubeX/ClashX.Meta/releases) | [教程](https://clashke.com/clashx-meta/) |
| Clash Meta for Android | Android | [Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) | [教程](https://clashke.com/clash-meta-for-android/) |
| FlClash | Win / macOS / Linux / Android | [Releases](https://github.com/chen08209/FlClash/releases) | [教程](https://clashke.com/flclash/) |
| Hiddify | Win / macOS / Linux / iOS / Android | [Releases](https://github.com/hiddify/hiddify-app/releases) | [教程](https://clashke.com/hiddify/) |
| Clash Nyanpasu | Win / macOS / Linux | [Releases](https://github.com/LibNyanpasu/clash-nyanpasu/releases) | [教程](https://clashke.com/clash-nyanpasu/) |
| Bettbox | Win / macOS / Linux / Android | [Releases](https://github.com/appshubcc/Bettbox/releases) | [getbettbox.org](https://getbettbox.org/) |
| ClashBox | Android | [Releases](https://github.com/xiaobaigroup/ClashBox/releases) | [clashbox.org](https://clashbox.org/) |
| Sparkle | Win / macOS / Linux | [Releases](https://github.com/xishang0128/sparkle/releases) | [getsparkle.org](https://getsparkle.org/) |

---

## 已停更（仅备份 / 对照）

新环境请优先上一节。下列保留链接，方便迁移对照，不建议作为默认安装来源。

| 客户端 | 平台 | 备份 / 旧发布 | 教程 |
|:-------|:-----|:--------------|:-----|
| Clash for Windows | Win / macOS / Linux | [备份](https://github.com/clashke/Clash-for-Windows) | [教程](https://clashke.com/clash-for-windows/) |
| ClashX | macOS | [备份](https://github.com/clashke/ClashX) | [教程](https://clashke.com/clashx/) |
| Clash for Android | Android | [备份](https://github.com/clashke/Clash-for-Android) | [教程](https://clashke.com/clash-for-android/) |
| Clash Verge（原版） | Win / macOS / Linux | [Releases](https://github.com/zzzgydi/clash-verge/releases) | [clashverge.org](https://clashverge.org/) |
| ClashN | Windows | [Releases](https://github.com/2dust/clashN/releases) | [getclashn.org](https://getclashn.org/) |

---

## 节点与机场

客户端只解决「怎么连」；节点来自你自己的订阅。下列为常见入口（自行甄别稳定性与条款）：

| 名称 | 一句话 | 链接 |
|:-----|:-------|:-----|
| 扬帆云 | IPLC 专线向，流媒体 / AI 向 | [优惠入口](https://clashke-github.affout.com/yangfanyun/) |
| 疾风云 | 性价比 IPLC，晚高峰向 | [优惠入口](https://clashke-github.affout.com/jfcloud/) |
| 大哥云 | 老牌中转隧道 | [优惠入口](https://clashke-github.affout.com/dageyun/) |
| 龙猫云 | 高品质 IPLC 加密隧道 | [优惠入口](https://clashke-github.affout.com/totorocloud/) |
| 肥猫云 | 专线中转，设备数较宽 | [优惠入口](https://clashke-github.affout.com/fatcatcloud/) |

更多整理：

- [Clash订阅节点推荐](https://github.com/clashke/ClashNode)
- [Clash机场推荐](https://clashke.com/node/)

导入后若测速异常，回到上文 FAQ 第 5 条与故障排查 B/C。

---

## 本仓怎么用

1. 被某个报错卡住 → 先翻「常见问题」，再走「故障排查流」。
2. 已决定平台 → 在「仍在维护」表里点 Releases，再打开对应教程。
3. 需要订阅 →「节点与机场」；不要把机场宣传页当成客户端官网。
4. 本页月份由例行任务更新；改文案时不要拆散 `YYYY年M月更新` 与徽章 `Update-YYYY.MM`。

站内导航：[Clash Releases 汇总](https://clashke.com/clash-releases/)

---

## 免责声明

本仓库仅汇总公开客户端与教程链接，不提供翻墙服务，不保证第三方节点可用性或合法性。请遵守当地法律法规与各应用商店、仓库的许可条款。下载请以官方 Releases / 商店页面为准；本页星标图与维护月份不代表任何客户端的发版承诺。

---

## 如果您觉得本工具对您有帮助，不妨在左上角点亮一颗小星星，以示鼓励！

<p align="center">
  <a href="https://github.com/clashke/Clash/tree/star-history">
    <img alt="Star History Chart" src="https://raw.githubusercontent.com/clashke/Clash/refs/heads/star-history/star-history.svg" />
  </a>
</p>
