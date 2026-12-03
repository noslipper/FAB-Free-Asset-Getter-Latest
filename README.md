**中文** · [English](#fab-free-asset-getter)

# FAB免费资产获取器

这是一个 Tampermonkey 脚本，在 fab.com 上把免费资产批量收进你的 FAB 库。

## 功能

- 任意 `fab.com` 页面右下角出现「FAB 批量入库」面板，点一下就开始扫描并领取
- 扫描范围跟着页面走：全站免费、某个发行商、关键词、左侧类别、频道页，页面上的筛选（含多选）与排序都算数
- 免费资产同时有个人许可和专业许可时，优先领取专业许可；只有个人许可的照常领取个人许可
- 边扫边存，速度约每秒 12 条；中途停下可以接着上次继续
- 入库后卡片当场变成「已保存在我的库中」并扫一道光，面板上方同时弹出气泡提示
- 一次存多少可调：滑杆 13 个档位（1 ~ 5000），也可直接手输，`↺` 回到默认 100
- 两个开关：跟随卡片滚动、入库特效，默认开启
- 面板状态里显示当前登录的账号，一眼就能确认这次入库用的是你的账号
- 界面支持 14 种语言，自动跟随站点语言
- 扫到末尾、队列清空后，全屏播放一段完成特效
- 合集等无法直接入库的免费资产改为自动加入购物车，扫完后一次性结账；结账完成才播放完成特效
- 面板可拖拽、可折叠：拖动标题栏移动位置，双击标题折叠成迷你条，折叠后按最近一侧停靠
- 「结账(n)」旁提供「清空购物车」，点一下即整包清空并刷新页面
- 两个快捷入口：**Megascan** 带 Quixel 图标，直达 Quixel Megascans 的免费资产（最新发布排序）；**免费资产** 直达全站免费资产（最新发布排序）

## 安装方法

1. 先装 Tampermonkey 扩展：
   - Chrome: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
   - Firefox: [Tampermonkey](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/)
   - Edge: [Tampermonkey](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)

2. 安装脚本：
   - 方法1：在 [Greasy Fork](https://greasyfork.org/zh-CN/scripts/534044-fab-free-asset-getter) 页面点击「安装此脚本」
   - 方法2：点击[这里](chrome-extension://dhdgffkkebhmkfjojejmpbldmpobfkfo/options.html#nav=utils-tab)打开 Tampermonkey 的实用工具标签，然后从 URL 安装：
     ```
     https://raw.githubusercontent.com/noslipper/FAB-Free-Asset-Getter-Latest/refs/heads/main/fab.js
     ```
   - 方法3：打开 Tampermonkey Dashboard -> 添加新脚本，复制粘贴 `fab.js` 的内容

## 使用方法

1. 登录 FAB，打开要处理的页面，例如全站免费 `https://www.fab.com/search?is_free=1`
2. 按需设置「批量」，点「开始入库」
3. 要停就点「暂停」，已扫到的点「入库(n)」补领；「清空记录」清掉断点

## 注意事项

- 使用前请先登录 FAB 账号
- 已在库中的资产会自动跳过
- Edge 需在扩展页开启 Tampermonkey 的「允许用户脚本」开关（edge://extensions -> Tampermonkey -> 详细信息 -> 允许用户脚本），否则脚本不会运行
- 运行时让标签页保持在前台，后台标签会被浏览器降速
- 遇到 FAB 限速脚本会自动放慢并等待，稍等片刻即可

## 版本历史

- **v3.8.8** — 主要变化：
  - **把服务器错误从限速里分出来**：FAB 对个别 listing 的 `add-to-library` 会稳定回 500（本次复现的是 `0a2af251`，一个在免费搜索里出现的付费档）。旧逻辑把 `>=500` 和 `429` 当成同一件事：并发从 10 一路降到 6 甚至更低，面板写「被限速」，再加上全局暂停闸门，一轮跑不了多久就停住——这正是「运行一小会儿就限速」的来源。现在只有 429 才降并发；5xx 单独计数，同一条 listing 最多请求两次即记为失败，连续 5 次才暂停 15 秒，暂停提示写「服务器出错」而不是「限速中」。
  - **购物车写满不再拖死整轮**：购物车加购连续 3 次回 5xx 时判定为购物车已满，提示先结账，并停止继续加购；同一轮里的普通入库不受影响。
  - **同一个浏览器只允许一份脚本在跑**：运行期间在 `localStorage` 写一把 9 秒过期的锁，每 3 秒续期，结束或点「停止」立即释放。第二份脚本（另一个标签页、另一份旧版本）点开始会提示「另一个脚本实例正在运行」并退出，不再出现两份脚本同时领同一批资产、互相覆盖进度。
  - 实测：同一个付费 listing 连续 500 时，并发保持 10、无暂停、失败按条记录；人为放一把他人持锁后点「开始入库」被拒绝；锁随运行结束释放。

- **v3.8.6** — 主要变化：
  - **只跑顶层文档，不再在子框架里起第二份**：FAB 的 3D 预览放在子框架（iframe）里，userscript 会注入每一个匹配 `@match` 的框架。框架里那份脚本在**自己的文档**里另建一个面板，两个文档互相看不到对方的节点，任何顶层去重都不可能清掉它——这就是预览区中间那张卡片的来源。现在脚本在非顶层文档直接返回，元数据同时加上 `@noframes`。
  - 实测对照（同一页面，父文档 + 同源子框架各加载一份脚本）：3.8.5 父文档 1 个面板、子框架内 1 个面板且子框架存在脚本实例；3.8.6 父文档 1 个、子框架 0 个且子框架内无脚本实例。

- **v3.8.5** — 主要变化：
  - **任何情况下只保留一个面板**：此前去重只比对 `id`，而且在 0.25、1.2、4 秒查三次就结束，脚本里的两处“先查再建”仍可能同时通过，站点在路由切换时复制出的子树也会带着同一个 `id` 留在页面上，于是出现两个卡片。现在改为按节点身份判定，只保留本实例那一个，其余一律移除。
  - **面板挂到 `<html>`**：`position: fixed` 的元素如果祖先带 `transform`，会相对该祖先定位——这就是副本出现在页面中间、而不是右上角的原因。挂到根元素后位置只跟视口有关。
  - **持续守护而不是查三次**：页面不再只在那三个时间点检查，改用 MutationObserver（200 毫秒去抖）加 5 秒一次兜底，几分钟后冒出来的副本同样会被清掉；面板被站点挪进别的容器时会被移回根元素。
  - **两份脚本同时存在时有明确归属**：后启动的实例通过 `window.__FAB_BFG_OWNER` 接管页面，旧副本自动摘掉自己的面板并暂停，不会互相反复删除造成闪烁。

- **v3.8.4** — 主要变化：
  - **索引被拒绝不再等于扫描结束**：索引请求失败时，旧代码只记一行日志、等 1.5 秒就返回，页计数与各种连续计数都不动，主循环于是拿着同一个游标一直重试——扫描停在当时的条数上，之后再也不入库，界面上却一直显示“扫描中”。现在失败按次计数，按 5、10、20、40…秒指数退避，连续 8 次后停止本轮并在面板写明状态码，例如「已停止：索引被拒绝 status=429」。
  - **429 与 Retry-After 一起处理**：站点限流时会给出 `Retry-After`，旧代码忽略它，十个工作线程照旧并发敲门，站点的搜索与角标请求也被挤掉，页面因此弹出它自己的通用错误提示。现在所有请求共用一道暂停闸门：读到 `Retry-After` 就整轮暂停该时长（上限 900 秒），面板状态显示剩余秒数，闸门放开后自动继续。
  - **限流不再写成永久失败**：领取接口返回 429 时，该资产不再被写进永久失败记录，下一轮会重新尝试；只有真实的 4xx/5xx 结论才保留。
  - **失败记录可回查**：所有真实拒绝按时间、类型、状态码、URL 记入环形缓冲（保留最近 60 条，同时写入 `localStorage` 的 `fab_bfg_faillog_v3`），控制台执行 `FAB_BFG.failLog()` 即可看到，面板只显示最后一行的限制不再影响排查。
  - **导入节奏更稳**：`CONFIG.cooldownEvery` 由 800 改为 60，`cooldownMs` 由 3500 改为 6000，配合上面的暂停闸门，长时间批量入库更不容易触发站点限流。

- **v3.8.3** — 主要变化：
  - **合集按子项逐条核对归属**：`ownsBundledListing` 与 `acquired` 一样，只要拥有其中一条子资产就为真，不能用来判断“整包已拥有”。现在读取合集的子项清单，逐条查询状态，只有全部子项都已拥有才跳过；只拥有部分的合集照常领取或加入购物车。
  - **清空购物车改为一键执行并刷新页面**：去掉确认弹窗，点击后直接调用 `/i/cart/clear`，清空本地待结账清单与断点并提示，随后刷新页面，使站点自身的购物车角标与购物车页同步为已清空。
  - **购物车只放个人许可并回读实价**：列表接口对个别收费档位同样返回 0 价，加购时改为优先选取个人许可，并在加入后回读购物车单价；单价不为 0 的条目立即从购物车移除，避免把付费内容带进订单。
- **v3.8.2** — 主要变化：
  - **已拥有的合集不再进购物车**：合集是否整包已拥有改由 `/i/bundles/<uid>` 的 `ownsBundledListing` 判定。此前只看授权 id，已拥有的合集仍会被加进购物车，结账时整单报错；现在在领取阶段即跳过并计入「跳过」。
  - **面板新增「清空购物车」**：与「结账(n)」同行显示，二次确认后调用 `/i/cart/clear` 整包清空，同时清除本地待结账清单与断点记录；请求补齐 JSON 内容类型，不再因媒体类型不符被接口拒绝。
  - **购物车容量上限**：`CONFIG.cartMax` 默认 80。达到上限后停止加购并暂停本轮，避免购物车条目过多导致购物车页与 `/i/cart` 无法加载。
  - **面板可拖拽与折叠**：拖动标题栏移动面板，松手后按最近一侧停靠并记住位置；折叠为 260 px 迷你条、展开为 350 px，折叠按钮坐标保持不变，可反复开合，双击标题同样切换折叠。
  - **重试区分传输失败与服务端拒绝**：传输失败额外重试两次并延长退避，且不计入永久失败记录，下一轮会重新尝试；重试耗尽的 5xx 记录真实状态码，不再统一标为 `network`。领取接口对个别免费条目持续返回 5xx 时，改为把该免费许可放入购物车，避免既没入库也没进车。
- **v3.8.1** — 主要变化：
  - **每轮先回读最新页**：新上架的资产只会出现在按发布时间排序的索引头部，只从断点续跑永远看不到。现在每轮先按最新发布读头部 12 页（约 288 条），再跳回上次的断点继续，续跑不再漏掉刚上架的免费资产；头部页数由 `CONFIG.headPages` 控制。
  - **待结账清单与购物车对账**：面板显示「结账(n)」前、点击结账按钮前，都会回读 `/i/cart` 核对本地记录，购物车里已经不存在的条目自动剔除，不会再出现「按钮上写着有货、点进去是空车」。
  - **结账入口先探测**：点结账时先在后台核对购物车，确实有货才打开购物车页，购物车为空时直接提示并关掉空白标签页。
  - **清空记录更彻底**：清空记录会一并清除待结账清单与结账轮询，「结账(n)」按钮不再残留。
  - **页计数按轮重置**：`maxPages` 作为单轮上限，累计页数不再越跑越接近封顶。
- **v3.8.0** — 主要变化：
  - **合集归属判断更精确**：合集只要拥有其中任意一条子资产，状态接口就会返回「已拥有」，仅凭这一项会漏掉尚未拥有的合集。现在只有拿到真实的资产授权才判定为已拥有，其余合集照常加入购物车；判定方式可在 `CONFIG.bundleOwnedCheck`（`auto` / `on` / `off`）中切换。
  - **待结账清单不再重复**：已入库的资产不会再于下一轮恢复为待结账项；加购前先比对本地待结账记录，网络抖动也不会把同一条资产重复入车。
  - **结账后同步清理记录**：结账成功，或购物车已空却未入账时，都会一并清理本地待结账记录，下一轮可重新处理，不会卡在旧清单上。
  - **扫描上限与限速**：单次扫描上限放宽至 3000 页（约 7.2 万条，可覆盖全部免费目录），页码计数持久化，中断后从断点续跑；重复页判定阈值由 12 页放宽至 25 页，避免大账号扫描提前收尾；重试次数与请求间隔同步加大，降低触发站点限流的概率。
  - **面板只保留一个**：同一页面被注入多份脚本时只保留一个面板，不再出现两个卡片。
- **v3.7.9** — 主要变化：
  - **结账页不显示面板**：购物车页和 Epic 付款页不再挂面板，也不在那两页扫描，付款界面保持原样。
  - **扫描条件不撑爆面板**：条件摘要过长时截断显示，不会再出现整条付款链接铺满面板的情况。
- **v3.7.8** — 主要变化：
  - **只加免费档**：同一资产的专业版可能单独收费（个人版免费、专业版标价 333 之类），加购改为只在免费档里挑，优先专业版、没有才用个人版，购物车里不会再出现待付款条目。
- **v3.7.7** — 主要变化：
  - **合集不再被误判为已拥有**：账号只要拥有合集里的任意一条子资产，状态接口就返回「已拥有」，整包因此被跳过。合集现在不参与这项判断，一律走购物车。
  - **合集直通购物车**：合集不再先发一次注定返回 400 的领取请求，直接取许可加购，单条少一趟往返。
  - **请求超时**：单个请求 20 秒兜底，避免某条连接卡住让整轮停在原地。
- **v3.7.6** — 主要变化：
  - **合集走购物车**：合集（bundle）和同样无法通过领取接口入库的免费资产，脚本自动取用对应许可并加入购物车，扫完后在面板上给出「结账（n）」入口，一次性结账即可把它们收进库。
  - **结账后收尾**：结账页的人机验证需要本人完成，脚本会一直盯着购物车，等订单落地后核对库里是否真的到手，再计入新增并播放完成特效；购物车空了但库里没东西时不会报成功。
  - **加购补漏**：加购结束后回头核对购物车，漏掉的条目再补一次，避免出现「显示 12 条、车里只有 10 条」。
- **v3.7.5** — 主要变化：
  - **登录指示**：面板状态里显示当前登录的账号，未登录时直接标红提示，避免看着扫描有结果却一条都没进自己的库。
  - **完成特效**：扫到末尾、队列清空后播放一段全屏完成提示，汇总本次入库数量；关掉「入库特效」开关即可静默完成。
  - **合集如实报告**：合集类资产（bundle）无法通过领取接口入库，FAB 只提供购物车方式，脚本不再把它算作普通跳过，完成后单独说明这批合集的数量。
  - **收尾更准**：扫描结束前把队列里剩下的资产领完再判定完成，不会再出现「已完成」却还有几条没领的情况。
- **v3.7.4** — 主要变化：
  - **专业许可优先**：免费资产同时提供个人许可和专业许可时，领的是专业许可，不再落到个人许可上；只有个人许可的资产照常领取，不额外多跑一趟请求。
  - **扫描与入库同一身份**：搜索、核对、领取全部用你当前登录的账号发起，扫出来的清单与页面上看到的清单一致——之前用匿名身份读目录，同样的筛选会多出不在这页上的资产。
  - **入库速度**：不再一条条点页面上的按钮，改成成批把资产存进库里，速度从每秒 1 条左右提到每秒 12 条左右；中途停下可以接着上一次继续，网站限速时会自动放慢等待。
  - **边扫边存**：读到一批就开始存，不用等全部扫完；一次存多少可以自己调；暂停后点「入库(n)」能把已经扫描的一次存完。
  - **跟着页面走**：搜索词、发行商、左侧类别、排序都沿用页面当前的条件；多选的筛选项（例如格式同时勾 FBX 和 OBJ、同时勾多个发行商）也按页面原样一起带上，不会被压成只剩最后一项；从频道页进来同样生效；账号里已经设了「不显示库内资产」时，脚本不再重复核对。
  - **看得见的进度**：每存好一条，面板上方弹一条气泡；对应卡片当场变成「已保存在我的库中」并扫一道光；这一屏看不到的卡片会排队，滚到哪儿就依次亮到哪儿。
  - **操作细节**：批量滑杆停在 1 / 10 / 20 / 50 / 100 … 5000 共 13 个整数档，`↺` 回到默认的 100；扫描时页面不会自己乱滚；界面语言跟着站点自动切换，覆盖 14 种语言。
  - **快捷入口**：新增带 Quixel 图标的 **Megascan** 与 **免费资产** 两个跳转按钮，分别打开 Quixel Megascans 的免费资产与全站免费资产，均按最新发布排序；按钮颜色与运行按钮区分，文字随界面语言变化。
- v2.4.2：更新以匹配最新版FAB网站
- v2.0：完全重写以匹配新版FAB网站
- v1.0：初始版本

## 许可

AGPL-3.0-or-later

---

# FAB Free Asset Getter

A Tampermonkey script that collects all free assets from the FAB marketplace into your library in bulk.

## Features

- A "FAB Bulk Import" panel appears in the bottom-right corner of any `fab.com` page — press start and it scans and claims for you
- The scan follows the page: whole free catalogue, one seller, a keyword, the left-hand category tree or a channel page — every filter you see, multi-select included, and the ordering are the ones used
- A free asset that offers both a personal and a professional licence is claimed on the professional one; assets with a personal licence only are claimed as usual
- Scans and saves at the same time, at roughly 12 assets per second; a stopped run continues where it left off
- Each saved asset turns its card into the site's own "saved in my library" state with a light sweep, and pops a bubble above the panel
- Batch size is adjustable: a slider with 13 steps (1 – 5000) plus a free-form number box; `↺` restores the default 100
- Two switches: follow the cards, and import effects — both on by default
- The status row shows the account you are signed in with, so you can confirm at a glance whose library the run is filling
- The interface speaks 14 languages and follows the site's own language setting
- A full-screen finish effect plays once the last page is scanned and the queue is empty
- Bundles and other free types that the claim endpoint refuses are put in the cart automatically; one checkout at the end collects them, and the finish effect waits for that order
- The panel can be dragged and collapsed: drag the title bar to move it, double-click the title to fold it into a mini bar, and it docks to the nearest side on release
- A cart clear button sits next to Checkout(n) and empties the whole cart on one click, then reloads the page
- Two shortcuts: **Megascan**, with the Quixel mark, opens the Quixel Megascans free listings sorted by newest; **Free assets** opens the whole free catalogue in the same order

## Installation

1. First, install the Tampermonkey browser extension:
   - Chrome: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
   - Firefox: [Tampermonkey](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/)
   - Edge: [Tampermonkey](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)

2. Install the script:
   - Option 1: click "Install this script" on the [Greasy Fork](https://greasyfork.org/zh-CN/scripts/534044-fab-free-asset-getter) page
   - Option 2: open Tampermonkey's utilities tab from [here](chrome-extension://dhdgffkkebhmkfjojejmpbldmpobfkfo/options.html#nav=utils-tab) and install from this URL:
     ```
     https://raw.githubusercontent.com/noslipper/FAB-Free-Asset-Getter-Latest/refs/heads/main/fab.js
     ```
   - Option 3: open the Tampermonkey dashboard, add a new script and paste the contents of `fab.js`

## Usage

1. Sign in to FAB and open the page you want to work on, for example the whole free catalogue at `https://www.fab.com/search?is_free=1`
2. Set the batch size if you need to, then press Start
3. Press Pause to stop; anything already scanned can be saved with the Import(n) button, and Clear wipes the saved progress

## Notes

- Sign in to your FAB account first
- Assets already in your library are skipped automatically
- On Edge you must enable Tampermonkey's "Allow user scripts" switch (edge://extensions -> Tampermonkey -> Details -> Allow user scripts), otherwise the script will not run at all
- Keep the tab in the foreground: background tabs get their timers throttled
- If FAB starts throttling, the script slows down and waits by itself — a short pause is enough

## Version History

- **v3.8.8** — what changed:
  - **Server errors are no longer treated as rate limiting**: FAB answers 500 for a few listings on `add-to-library` every time (reproduced with `0a2af251`, a paid tier that shows up in the free search). The old code handled `>=500` exactly like `429`: concurrency stepped down from 10 to 6 and lower, the panel said "throttled", and the global pause gate stopped the run after a short while - which is where "it slows down after a moment" came from. Now only 429 lowers concurrency; 5xx is counted apart, one listing is tried twice at most and then filed as failed, and five in a row pauses 15 seconds under a "server error" status instead of a throttle status.
  - **A full cart no longer stalls the run**: three consecutive 5xx from `cart/items` is read as a full cart - the run says to check out and stops adding, while ordinary claims in the same run keep going.
  - **One copy of the script per browser**: a 9-second lease in `localStorage`, renewed every 3 seconds and released on finish or Stop. A second copy - another tab, or an older version - is told another instance is running and exits, so two copies can no longer claim the same assets and overwrite each other's progress.
  - Verified: with the same paid listing answering 500, concurrency stays at 10 and nothing pauses; a foreign lease makes Start refuse; the lease is released when the run ends.

- **v3.8.6** — what changed:
  - **Only the top document runs, no second copy inside a frame**: Fab keeps its 3D preview in an iframe, and a userscript is injected into every frame that matches `@match`. The copy inside that frame builds its own panel in its own document, and neither document can see the other's nodes, so no de-duplication in the top document could ever remove it - that is where the card in the middle of the preview came from. The script now returns immediately in any non-top document, and `@noframes` is declared in the metadata.
  - **Measured on the same page** (a parent document and a same-origin frame each loading the script): 3.8.5 gave one panel in the parent and one inside the frame, with a live script instance there; 3.8.6 gives one panel in the parent, none in the frame, and no script instance in the frame.

- **v3.8.5** — what changed:
  - **One panel, always**: the old de-duplication compared the id only and stopped looking after three checks at 0.25, 1.2 and 4 seconds. Two copies of the script could still pass the "check then build" test at the same moment, and a subtree the site cloned on a route change kept the same id, so two cards appeared. Ownership is now decided by node identity: this instance's panel is the only one kept.
  - **The panel is mounted on `<html>`**: a `position: fixed` element is positioned against any ancestor that carries a transform, which is why a copy showed up in the middle of the page instead of its corner. Mounted on the root element it only follows the viewport.
  - **Watched, not checked three times**: a MutationObserver (200 ms debounced) plus a five-second fallback replaces those three one-off checks, so a duplicate that appears minutes later is removed as well, and a panel the site moves into another container is put back on the root element.
  - **Two scripts at once have one owner**: the instance that boots last takes the page over through `window.__FAB_BFG_OWNER`; the older copy drops its own panel and pauses instead of the two deleting each other's work and flickering.

- **v3.8.4** — what changed:
  - **A refused index request no longer reads as the end of the catalogue**: on a failed index call the old code logged one line, slept 1.5s and returned with every counter untouched, so the main loop asked for the same cursor again and again - the scan froze at whatever count it had reached and nothing could be imported any more while the panel still said "scanning". Failures are now counted, backed off at 5, 10, 20, 40 seconds and so on, and after eight in a row the run stops and names the status, e.g. "Stopped: index refused status=429".
  - **429 and Retry-After are honoured together**: FAB sends `Retry-After` when it throttles, and ignoring it while ten workers kept knocking also starved the page's own search and badge requests, which is what makes the site show its generic error notice. Every request now passes one shared pause gate: the header pauses the whole run for that long (capped at 900 seconds), the panel shows the remaining seconds, and work resumes by itself.
  - **A throttle is no longer recorded as a permanent failure**: a 429 on the claim endpoint is not written into the permanent failure list any more, so the next run tries that asset again; only a real 4xx/5xx verdict is kept.
  - **The failures can be read back**: every real refusal is kept with its time, kind, status and URL in a ring buffer (last 60, mirrored to `localStorage` key `fab_bfg_faillog_v3`) and printed by `FAB_BFG.failLog()` in the console, so the single log line in the panel no longer limits what can be investigated.
  - **A steadier import rhythm**: `CONFIG.cooldownEvery` drops from 800 to 60 and `cooldownMs` rises from 3500 to 6000, which together with the pause gate keeps a long batch further away from the site's limits.

- **v3.8.3** — what changed:
  - **Bundle ownership is checked child by child**: `ownsBundledListing`, like `acquired`, turns true as soon as one bundled listing is owned, so it cannot answer "the whole bundle is already owned". The children are now read from the bundle and looked up one by one; only a bundle whose every child is owned is skipped, and a partly owned one is claimed or parked as usual.
  - **Clearing the cart is one click and refreshes the page**: the confirm box is gone. The button calls `/i/cart/clear` directly, drops the local pending list and break point, shows a notice, and then reloads the page so the site's own cart badge and cart page match the empty cart.
  - **Only the personal licence is parked, and the real price is read back**: the listing API reports a zero price for tiers the site still sells, so the personal licence is chosen first and the cart line is read back after adding; any line whose unit price is not zero is removed immediately, so nothing paid can reach the order.
- **v3.8.2** — what changed:
  - **Bundles you already own no longer reach the cart**: whole-bundle ownership is now read from `ownsBundledListing` on `/i/bundles/<uid>`. The previous check only looked for a licence id, so owned bundles were still parked in the cart and made the checkout reject the whole order; they are now skipped during the claim step and counted as skipped.
  - **A cart clear button on the panel**: it sits on the same row as Checkout(n), asks once, then calls `/i/cart/clear` to empty the cart and drops the local pending list and the saved break point with it. The request now carries a JSON content type, so the endpoint no longer refuses it.
  - **A cart capacity ceiling**: `CONFIG.cartMax` defaults to 80. Once the cart reaches it the script stops adding further items and pauses the run, so a long cart can no longer make the cart page and `/i/cart` stop loading.
  - **The panel can be dragged and collapsed**: the title bar moves the panel, and on release it docks to the nearest side and remembers that position. Collapsed it becomes a 260 px mini bar, expanded 350 px, with the collapse button keeping the same coordinates so it can be toggled repeatedly; double-clicking the title does the same.
  - **Transport failures are retried apart from server refusals**: a lost connection gets two extra attempts with a longer backoff and is not stored as a permanent failure, so the next run tries that asset again; a 5xx that survives every retry keeps its real status instead of being reported as `network`. When the claim endpoint keeps answering 5xx for one free item, its free licence is put in the cart instead, so the asset no longer ends up neither claimed nor parked.
- **v3.8.1** — what changed:
  - **The head of the index is re-read every run**: newly published assets only appear at the top of the newest-first index, and a run that only resumes the saved cursor never sees them. Each run now walks the newest 12 pages (about 288 listings) first and then jumps back to the saved break point, so newly listed free assets are no longer missed. The window size is `CONFIG.headPages`.
  - **The pending list is reconciled with the real cart**: before the panel advertises Checkout(n), and before the checkout button opens the cart, the local list is checked against `/i/cart` and entries the cart no longer holds are dropped, so a button that claims items can never lead to an empty cart.
  - **The checkout entry probes first**: clicking checkout checks the cart in the background and opens the cart page only when it really holds something; an empty cart gets a notice and the blank tab is closed again.
  - **Clearing records is thorough now**: clearing also removes the pending-cart list and the checkout poller, so the Checkout(n) button no longer survives a clear.
  - **The page counter restarts every run**: `maxPages` is a per-run ceiling, so a lifetime counter can no longer creep towards the cap.
- **v3.8.0** — what changed:
  - **Sharper bundle ownership test**: a bundle reports itself as owned as soon as the account owns any single listing inside it, and that flag alone skipped bundles that were never acquired. Only a real entitlement now counts as ownership; every other bundle still goes to the cart. The behaviour is switchable through `CONFIG.bundleOwnedCheck` (`auto` / `on` / `off`).
  - **No duplicate pending cart items**: assets already in the library are never restored as pending cart items on the next run, and the local pending record is checked before adding, so a network hiccup cannot put the same asset into the cart twice.
  - **Records are cleared after checkout**: a completed order, or an emptied cart that acquired nothing, clears the matching local pending records, so the next run can retry them instead of being stuck on an old list.
  - **Scan ceiling and throttling**: one run may now walk up to 3000 pages (about 72k listings, enough for the whole free catalogue), the page counter persists so an interrupted run resumes where it stopped, and the repeated-page threshold rises from 12 to 25 pages so a large account no longer ends its scan early; retries and request spacing were widened to lower the chance of tripping the site throttle.
  - **One panel per page**: when several copies of the script are injected into one page, only a single panel survives instead of two overlapping cards.
- **v3.7.9** — what changed:
  - **No panel on the checkout pages**: the cart page and the Epic payment page no longer host the panel and are not scanned, so the payment screen stays as the site renders it.
  - **Scope summary no longer floods the panel**: a long filter summary is truncated instead of printing a whole payment URL across the panel.
- **v3.7.8** — what changed:
  - **Free tiers only**: the professional tier of one listing can be sold separately while the personal tier is free, so carting now picks among free tiers only, preferring professional and falling back to personal. No payable line can enter the cart.
- **v3.7.7** — what changed:
  - **Bundles are no longer misread as owned**: owning any single listing inside a bundle makes the state endpoint answer acquired, which used to skip the whole bundle. Bundles are now excluded from that check and always go to the cart.
  - **Bundles go straight to the cart**: the claim request that could only return 400 is skipped, so each bundle costs one less round trip.
  - **Request timeout**: a 20 second ceiling per request, so one stalled connection cannot freeze the run.
- **v3.7.6** — what changed:
  - **Bundles go through the cart**: bundles, and any other free type the claim endpoint refuses, are added to the cart with the right licence automatically; when the scan ends the panel offers a Checkout(n) entry that collects them in one order.
  - **The finish waits for the order**: the human check on the checkout page stays with the person, so the script watches the cart, then verifies the library really has the assets before counting them and playing the finish effect; an emptied cart with nothing acquired is reported as a miss, not a success.
  - **Second pass on the cart**: after adding, the cart is read back and anything missing is added again, so the count on screen matches what is really in the cart.
- **v3.7.5** — what changed:
  - **Signed-in indicator**: the status row shows the account the run is using and flags a signed-out session, so a scan that saves nothing to your library is visible immediately.
  - **Finish effect**: a full-screen completion animation plays once the last page is scanned and the queue is drained, summarising how many assets were saved; turn the effects switch off for a quiet finish.
  - **Bundles reported honestly**: bundle listings cannot be claimed through the library endpoint, FAB only offers the cart for them, so they are no longer counted as ordinary skips and their number is reported at the end.
  - **Cleaner finish**: the remaining queue is drained before a run is declared complete, so a finished run no longer leaves a few assets unsaved.
- **v3.7.4** — what changed:
  - **Professional licence first**: when a free asset offers both a personal and a professional licence, the professional one is claimed instead of the personal one; assets with only a personal licence are claimed as before, with no extra request.
  - **One identity for scan and save**: search, ownership check and claim all run under the account you are signed in with, so the list scanned matches the list on the page — reading the catalogue anonymously used to bring back assets this page never showed under the same filters.
  - **Import speed**: instead of clicking through the page one item at a time, assets are saved in batches, lifting the rate from about 1 per second to about 12 per second; a stopped run picks up where it left off, and the script slows down and waits by itself when the site starts throttling.
  - **Scan and save at once**: saving starts as soon as a batch is read, no need to finish scanning first; the batch size is yours to set; after a pause, Import(n) saves everything already scanned in one go.
  - **Follows the page**: search term, sellers, the left-hand category tree and sorting all match what the page is showing, including when you come in from a channel page; multi-select facets (two formats such as FBX and OBJ at once, several sellers) are carried through exactly as the page has them instead of collapsing to the last value; if your account already hides library items, the duplicate check is skipped.
  - **Visible progress**: a bubble pops up above the panel for each saved asset; the matching card switches to the saved state on the spot with a light sweep; cards outside the viewport queue up and light up one by one as you scroll to them.
  - **Small details**: the batch slider stops at 13 whole steps (1 / 10 / 20 / 50 / 100 … 5000) and `↺` puts it back to 100; scanning never scrolls the page by itself; the interface language follows the site and covers 14 languages.
  - **Shortcuts**: two new jump buttons, **Megascan** with the Quixel mark and **Free assets**, open the Quixel Megascans free listings and the whole free catalogue, both sorted by newest; their colours differ from the run buttons and the labels follow the interface language.
- v2.4.2: Updated to match the latest FAB website
- v2.0: Rewritten to match the new FAB website
- v1.0: Initial version

## License

AGPL-3.0-or-later
