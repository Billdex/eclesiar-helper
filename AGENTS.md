# AGENTS.md

本文件面向在本仓库工作的 AI 代理与协作者，只记录项目特有约定；通用工作原则沿用全局配置（`~/.dsh/AGENTS.md`）。

**文档分工**：`README.md` 面向玩家，只保留安装、更新与「功能一览」，不写实现细节与逐页操作说明；本文件面向开发者（约束、结构、口径、验收）；`docs/data-cache.md` 说明数据访问层的现状机制（分层、TTL、缓存、订阅、调试），解释「为什么这么设计」，**约束与验收仍以本文为准**（两者冲突时以本文为准并先改本文）。README 描述玩家能看到什么。

## 1. 项目概览

- 目标：为多人在线经济 / 政治模拟游戏 Eclesiar（<https://app.eclesiar.com/>）提供 Tampermonkey 用户脚本。
- 非官方工具：只读公开行情、只在本地计算；不写游戏数据、不自动下单。
- 分发：GitHub 仓库 + jsDelivr。唯一安装产物是 `eclesiar-helper.user.js`，`eclesiar-helper.meta.js` 只供油猴检查更新。
- 技术背景：游戏是 Vite + React + React Router 单页应用（`window.__reactRouterVersion`），页内跳转必须遵守 §5 的 `route.goto` 规则。
- 当前版本以脚本 `@version` 为准（README 首部的「当前版本 **vX.Y.Z**」必须同步）；发版流程见 §7。

## 2. 模块与数据

### 2.1 模块

| 模块 | 位置 | 说明 |
| --- | --- | --- |
| `fx` | 面板「汇率」 | 全球法币挂单 → 买卖最优价与目标额度加权均价；置顶国籍国 / 所在国汇率 |
| `goods` | 面板「市场」 | 各国市场成品 / 原材料折算黄金；采购 / 销售两种口径（销售可选市场价 / 最优价，仅成品）；采购武器 / 飞机 / 食物时每行另列效益（伤害倍率 / 恢复体力 / 机票的消耗体力与体力成本）与「每单位效益折多少金」；按国名 / 法币搜索；流亡政府单列 |
| `business` | 面板「工商」 | 子面板注册表 `registerBusinessPane()`，现有「工业」「税费」「工作」 |
| `about` | 面板「设置」 | 专用 API 密钥、功能开关（「使用金价换算」主开关 + 「计算商品价值」/「仓库资产统计」两个分项 + 地区入口 + 「根据本地时区显示时间」）、版本检查、快捷键、链接、重置 |
| `marketBadge` | 游戏商品市场页 | 列表起价、「实收金额」旁追加折算金价（只读节点） |
| `workGold` | 游戏工作页 | 「税后工资 · 每班」下追加「≈ 金额 + 金图标」只读小字；开关跟随「使用金价换算」主开关 |
| `wageGold` | 游戏公司管理页（`/factories` 的「管理」弹层、`/business/{id}` 的「员工」与「招聘信息」区） | 「工资总额每天最多 X CNY」右侧、每行原始薪资与「实得」之间、招聘「你支付」步进器下方追加「≈ 金额 + 金图标」只读小字；口径是「用黄金买这笔法币」；开关跟随「使用金价换算」主开关 |
| `factoryValue` | 游戏公司管理页（同上弹层与详情页） | 「每班次产量 +35 谷物」下方、员工列表上方的「最近 7 天 +1,691」右侧、员工行产量数字右侧追加「价值 XXXX + 金图标」只读小字；口径是「产量 × 该商品全球最低采购价」；开关跟随「使用金价换算」+「计算商品价值」，进入本页时按需加载行情；行情未到时在产量卡末尾补一行灰字「正在加载全球行情…」（`data-eh-factory-hint`，抓完自动移除） |
| `storageValue` | 游戏仓库弹层（`/storage`、`/storage/country/{id}`、`/storage/holding/{id}`） | 每个分类分组标题的「N 堆 · M」右侧追加「价值 XXXX + 金图标」；容量图例下方的总计区共四行：「总资产」单独一行（商品 + 商品市场订单 + 持有货币 + 货币市场挂单 + 公司建筑，未加载的项按 0 计），第二行是「仓库商品价值」与「商品市场订单」，第三行是「持有货币价值」与「货币挂单价值」，第四行是「公司建筑价值」；商品库存走接口、单价走行情（件数 × 全球最低采购价），商品市场订单走 `POST /market/get/sell`（表单 `type=ALL&page=…&limit=100`）分页取全部卖单后按当前页面实体筛选、件数 × 全球最低采购价（不读挂单自己标的价），货币走钱包余额 × 换汇买单（个人仓库用玩家钱包；看国库 / 集团时用库存接口自带的 `wallets`，不读玩家钱包），挂单走 `GET /market/coin/my` 匹配当前页面实体后按卖出货币合并数量 × 当前换汇买单（不读挂单自己的 `rate`），公司建筑走公司清单接口（个人 `GET /jobs/companies/fragment/mine`、集团 `GET /holding/details/{id}`、国家 `GET /country/details/{id}`）后按品质定价（Q1–Q5 = 10 / 20 / 60 / 170 / 370 金，所有产业同价，不看行情）；分类徽标与总计区都跟「仓库资产统计」（整页统计都由它控制：关掉就整块不画），这一块自己按需拉行情与商品卖单，**不依赖**「计算商品价值」（关掉商品换算，分类徽标与总计里的「仓库商品价值 / 商品市场订单」照常算），都挂在「使用金价换算」主开关下面；「仓库资产统计」打开且行情未到时，才在容量块下方补一行灰字「正在加载全球行情…」（`data-eh-storage-hint`，抓完自动移除） |
| `bankValue` | 游戏银行页（`/bank` 与 `/country/{id}/bank`，`.bank-modal-body` 在场即挂载） | 「货币清单」标题右侧追加「总价值 ≈ XXXX + 金图标」，每张货币卡片金额右侧追加「≈ XXXX + 金图标」；余额走 `getuser` 的 `wallet`（看别国时走 `GET /country/details/{id}` 的 `wallet`）、汇率走 `coinBook` 的买单，口径是「金额 × 卖法币换金的最优买单」，金币按面值 1:1；开关跟随「使用金价换算」主开关 |
| `chatTime` | 游戏聊天面板（`[data-onboarding-anchor="chat-panel"]`，任意页面上的浮层）、通知列表（`/zh-CN/notifications`，`ul.notifications-modal-list time[title]`；分组标题「今天 / 昨天」是**游戏日**，不动）、顶部 HUD（「第 N 天 · DD/MM · HH:MM:SS」）与报纸（`nm-` 命名空间：刊头 `.nm-edition-line`、元信息 `.nm-meta-strip strong`、读者来信 `.nm-l-time`；列表条目为 `svg.lucide-clock` 紧邻的日期，出现在 `/article/*` 与 `/newspapers`；`/newspapers` 的卡片是 `button[class*="newspaper-public-article-card"]` 内的日期 `span`） | 把消息时间与 HUD 都换成本地时区：消息正文 `HH:mm`、不在本地今天时补成 `MM-DD HH:mm`，**通知列表每条都写 `MM-DD HH:mm`**（分组按游戏日换日，只写时分看不出本地是哪天），完整本地日期与游戏原始时间写进 `title`；HUD 改成本地 `HH:MM:SS`，日期同步成本地（「第 N 天」不动）；日期格式由「日期格式 YYYY-MM-DD」开关决定（默认开 = `MM-DD`，关 = 游戏 `DD/MM`）；时区偏移**从 HUD 原文实测**（先读、记下偏移，再改写），不写死 UTC；原文按元素记在 WeakMap 里，关开关即还原；「根据本地时区显示时间」与「日期格式 YYYY-MM-DD」两个开关互相独立（前者管时钟与消息，后者只管日期顺序），都默认开启、都独立于金价主开关。报纸的完整日期是 `DD/MM/YYYY`：开关开 = `YYYY-MM-DD`、关 = 游戏原文；**只有读者来信带时分（`DD/MM/YYYY HH:mm`）才做时区换算**（跨日时日期一并变、`title` 写本地时间与游戏原始时间），刊头 / 元信息 / 列表条目只有日期，只重排顺序、不换日；刊头的日期与版别（`02/12/2026 · Italy版`）在同一个文本节点里，按文本节点替换日期那一段，其余原样保留；`/newspapers` 卡片的日期 `span` 里还带着时钟 `svg`，也只能改文本节点（整段替换 `textContent` 会把图标删掉），原文连同节点引用一起记进 WeakMap |
| `regionJump` | 游戏商品市场页 | 「你当前不在该国家」横幅下追加该国地区按钮 |
| `marketJump` | 跳转落地后 | 消费 `sessionStorage` 意图，点一次游戏自己的分类 / 品质筛选 |
| `convert` / `fxAuto` | 设置页「功能开关」与插件启动 | `convert` 是金价换算的三个开关（主开关 + 商品换算 / 仓库资产两个分项，默认全开，主开关沿用旧 `marketBadge` 键；关主开关会把两个分项一起关掉并落盘，重新打开不自动恢复）；`fxAuto` 只在主开关打开时于启动后延迟 3 秒预抓一次汇率，**只抓买单侧**（币种数个请求），不轮询 |

各模块的口径、排序与展示规则见 §2.3；README 只保留面向玩家的功能概览。

### 2.2 共享数据源

| 数据源 | 内容 | 缓存 | 使用方 |
| --- | --- | --- | --- |
| `apiCache`（请求层） | 接口级缓存与请求去重：key = 接口 + 规范化参数，负责 TTL、失败冷却、in-flight 合并、空结果标记、按前缀失效（认接口边界，`/countries` 不会误伤 `/countries/summary`）与「在途结果不落回旧缓存」 | 见 §5 `9.0`（行情 10 分钟；账号与个人资料 10 秒；岗位 2 分钟；用量 60 秒；库存、货币挂单、商品市场卖单、公司清单与国家详情 60 秒；国家清单与税率页面级） | 全部数据源 |
| `coinBook` | 单币种挂单簿（`/market/coin/get`，买卖各一个 key）：`quote` / `ensureMany(ids, sides)` / `load` 批次句柄。`sides` 传 `'BUY'` 只拉「卖法币换黄金」那一侧、传 `'SELL'` 只拉「花黄金买法币」那一侧；**只做货币折金的地方必须传 `'BUY'`**，两侧都要看的只有「汇率」面板 | 10 分钟（`API_TTL.coin`），请求层失败冷却 60 秒；页面徽标自己另按币种节流 60 秒、失败后 5 分钟再试（见 §2.3） | 汇率、商品采购、商品销售、税费折金、`marketBadge`、`wageGold`、`bankValue` |
| `fxFeed` | 国家清单、税率与工资法；「汇率」面板的展示快照（`quotes` 只是 coinBook 的渲染视图）；`ensureSides(sides)` 是「只补一个方向」的入口（启动预抓用 `'BUY'`、商品定价用 `'SELL'`；税费 / 岗位的折金有「缺买单退回买币价」的兜底，仍走完整一轮） | 国家清单与税率页面级（`apiCache`），失败冷却 60 秒 | 汇率、商品销售、税费、`marketBadge` / `wageGold`（国家清单） |
| `goodsSnapshot` → `goodsFeed` | 各国市场行情，抓完 `publish` 给 `goodsFeed`；单国 `/market/get` 的解析结果存在 `apiCache`。`goodsFeed.ensure()` 是「需要商品价值」的页面按需触发的唯一入口 | 10 分钟（`GOODS_CACHE_MS` / `API_TTL.goods`），空市场也记 | 市场页（面板与页面标注）、`factoryValue`、`storageValue`、`marketBadge` |
| `regionFeed` | 国家 → 地区清单（底层 `apiCache`，`ensure` / `refresh` 两个入口）；要的是地区本身（名称 / 建筑 / 按钮） | 10 分钟 | `regionJump`、工商「工业」 |
| `territoryFeed` | 各国领土数量 `GET /statistics/country?statistic=regions`（`data[].country.id` + `data[].value`）；只判断「是否流亡政府」的地方都用它，`value === 0` 即已失去全部领土，响应里没有的国家按「有领土」处理 | 10 分钟（`API_TTL.regions`），失败冷却 60 秒；只存内存 | 面板「市场」流亡标记、工商「税费」流亡标记 |
| `playerFeed` | 账号 id、国籍 id、所在国 id、最大体力（`maxEnergy` = `energy_bars.max_energy`），以及钱包余额（`wallet`：货币 id → 金额，只留持有中的项） | 10 秒，失败冷却 60 秒（`apiCache`） | 汇率置顶、商品销售、税费高亮、`marketBadge`、工作技能过滤取 id、`bankValue`、`storageValue`（个人仓库钱包 / 挂单归属；看国库 / 集团时改用库存接口自带的 `wallets`）、面板「市场」机票体力成本 |
| 国家详情 `countryWallet` | `GET /country/details/{country_id}` 的 `wallet`（`[{ code, amount }]`，公开资料）；只在看别国的银行页（`/country/{id}/bank`）时用，货币 id 由 `fxFeed.ensureCountries()` 的代码反查 | 60 秒（`API_TTL.countryWallet`），失败冷却 60 秒；只存内存 | `bankValue` |
| `profileFeed` | `GET /user/profile/{account_id}` 的 `economic_level`（公开资料，只取这一个字段） | 10 秒，失败冷却 60 秒（`apiCache`，key 含 id） | 工商「工作」技能过滤 |
| 仓库库存 | 个人 `GET /account/inventory`、国库 `GET /country/{id}/inventory`、集团 `GET /holding/{id}/inventory`；只取各项的 `name` / `quality` / `amount`（分类键 `food` / `weapons` / `tickets` / `raw` / `consumables`）；国库 / 集团响应还带 `wallets`（`[{ currency_id, code, value }]`），总计行的货币部分直接用它；`wallets` 没值一律按 0 计（可能是没钱，也可能是没权限，**不区分**） | 60 秒（`API_TTL.inventory`），失败冷却 60 秒；只存内存 | `storageValue` |
| 货币市场挂单 `GET /market/coin/my` | 只取 `offers` 的 `selling_currency_id` / `amount` / `owner`（`{ id, type }`）与 `entities`；一份响应含账号 + 有权限的集团 / 国家挂单，按当前仓库实体筛选（个人 = `owner.type=account` 且 id = `playerFeed.accountId`，账号还没读到时退用 `entities` 的 `self` 实体；集团 = `holding` 且 id = 路由 id（也认 `entities` 里 `holdingid` / 实体 id 的对齐，只有一个集团实体时兜底）；国家 = `owner.type=country` 且 id = 路由 id，id 对不上时若 `entities` 里只有一个 `scope=country` 的实体就用它兜底）；`buying_currency_id` 只是换汇目标，不参与计算 | 60 秒（`API_TTL.coinOrders`），失败冷却 60 秒；只存内存 | `storageValue` |
| 商品市场卖单 `POST /market/get/sell`（表单 `type=ALL` / `page` / `limit=100`；只认 POST，GET 会 404 / 405） | 只取 `offers` 的 `name` / `quality` / `supply` / `owner`（`{ id, type }`）；一份响应是**所有人**挂在交易所还没卖掉的货，按当前仓库实体筛选（个人 = `owner.type=account` 且 id = `playerFeed.accountId`；集团 / 国家 = 类型为 `holding` / `country` 且 id = 路由 id）；`country` 是挂在哪国市场，`value` / `market_best_price` 是卖家报价，都不参与估值；分页在响应根上（`has_more` / `total` / `page`），一页 `limit=100` 不够就顺着翻，单轮最多 20 页，中途失败保留已读页并标 partial | 60 秒（`API_TTL.marketSells`），按「页」缓存、失败冷却 60 秒；只存内存 | `storageValue` |
| 拥有的公司清单（仓库总计行的建筑价值） | 三个接口各管一个实体：个人 `GET /jobs/companies/fragment/mine`（**必须用登录凭据**，专用密钥读不到自己的公司；只取 `companies[].name` / `type.name` / `type.quality`）、集团 `GET /holding/details/{id}` 与国库 `GET /country/details/{id}`（只取 `companies[].name` / `type` 字符串 / `quality`）；整份载荷交给 `apiCache`，别的字段不用 | 60 秒（`API_TTL.companies`），国家详情那一份沿用 `API_TTL.countryWallet`（与银行页共用 key）；失败冷却 60 秒；只存内存 | `storageValue` |
| 工作（页级缓存） | 遍历全部国家的 `GET /market/jobs/get?country_id=…&page=…` 岗位；缓存 key = 国家 + 页，门槛只决定读到第几页 | `apiCache` 2 分钟（空页也记），`destroy()` 后失效；不落盘 | 工商「工作」子面板 |

- 所有数据请求统一走 `apiClient.call`（负责并发、凭据与错误分类），不要自己 `fetch`；该出口服务全插件，不只是行情。请求的缓存与去重统一交给 `apiCache`，不要在各数据源里再写一套。
- 凭据变化（生成 / 保存 / 移除密钥、401）统一走 `dropSessionCache()`：清掉会过期的条目与 `coinBook.last`，保留页面级的国家清单与税率。
- 分页接口的 `pagination` 在响应根上，`call` 传 `{ object: true, full: true }` 才能拿到；`/market/jobs/get` 无岗位时可能不带 `data`，还要传 `allowEmpty`，并把 `total_records` 为 0 当作空结果，不要报「读取失败」；单页失败只跳过该页，不打断整轮。
- 账号信息固定 `POST /account/getuser`（`{ login: true }`，见 §3 第 5 条）。
- 领土接口 `GET /country/regions?country_id=…` 只发 GET（同地址 POST 会 404），`call` 要传 `noMethodRetry`；返回无 `data` 或空数组都表示已失去全部领土，需传 `allowEmpty` 才不当成坏载荷。**只判断「有没有领土」时不要用它**：`GET /statistics/country?statistic=regions` 一次返回所有国家的地区数（`data[].country.id` + `data[].value`），一个请求顶几十个，用 `territoryFeed`。

### 2.3 口径与展示规则

- **汇率**：价格单位统一为「黄金 / 1 单位法币」。买入 = 花黄金买法币，取卖单（asks）最低价；卖出 = 卖法币换黄金，取买单（bids）最高价。**只有这一页要同时看买卖两侧**；其它地方按需补挂单时只拉自己那一侧（货币折金 → `BUY`，商品成本 → `SELL`，见 §2.2 `coinBook`）。目标额度（默认 10，`fx:mode` 记黄金 / 法币口径）从最优档逐档吃单，给出成交量加权均价：吃满多档才在行尾补「均价」；吃不满时徽标换成成交均价并标「深度不足」。一轮数据到齐后按买入均价升序重排，缺失或失败的行排最后；加载中不排序。「全球汇率」顶部有搜索框，按法币代码 / 中英文国名子串过滤（不分大小写，只切显示、不重排、不重新请求，加载中也能过滤）；置顶行一起参与过滤，全部被过滤掉时在列表位置提示「没有匹配」。
- **商品采购**：取该国市场最低卖单价 × `rateFor`（买币最优价），不叠加进口税。行尾的「可买 N」是**该最低价上所有挂单的件数之和**：同一件商品可能有多条同价挂单（不同卖家），不能只取第一条的 `supply`；只有比当前最低价更低的挂单才重置价格与件数。武器（`Weapon`）、飞机（`Aircraft`）、食物（`Food`）与机票（`Airplane ticket`）每行另补一行效益标注（两段之间统一用「·」，金价一律写成黄金图标、不写「金」字）：武器 / 飞机是「伤害倍率 X · 每倍率 Y ⬤」，食物是「恢复体力 X · 每10点体力 Y ⬤」，机票是「消耗体力 X（ZZ%） · 体力成本 Y ⬤」。倍率取自 wiki「Weapons」页，按品质档 Q1–Q5 对应 Tier 1–5：武器 = 地面武器 2.5 / 3.1 / 3.9 / 4.9 / 6.1，飞机 = 空中武器 3 / 3.8 / 4.7 / 5.9 / 7.3；恢复体力 Q1–Q5 = 10 / 20 / 30 / 40 / 50 点。**每倍率 = 一件的黄金单价 ÷ 该档倍率**、**每 10 点体力 = 一件的黄金单价 ÷ 该档体力 × 10**（数值越小越划算；伤害不扣「无武器」的 1× 基础），缺汇率时显示「—」，推导写在悬浮说明里；效益值随所选品质走，切品质即重算。机票按品质扣最大体力的 40% / 30% / 20% / 10% / 0（Q5 不消耗体力）：**消耗体力 = 最大体力（`playerFeed.maxEnergy`，来自 `getuser` 的 `energy_bars.max_energy`）× 该档百分比**，**体力成本 = 消耗体力 ÷ 10 × 全球最便宜的「每 10 点体力」食物成本**（`goodsBestFoodPerTen()`：把所有国家的食物挂单放在一起比，每档 黄金单价 ÷ 恢复体力 × 10 取最小，跳过流亡政府与缺汇率的国家，与「全球最低采购价」同口径；所有国家行共用同一份，**不是**只看机票所在国的市场，悬浮说明点名取的是哪一国的哪一档）；最大体力还没读到、或所有国家都没有食物挂单时体力成本显示「—」并在悬浮说明里说清原因，Q5 恒为 0（0 照实写 0，不写「—」）。原材料不显示这一行。
- **商品销售**：价格 ×（1 − 增值税 − 进口税）× `sellRateFor`；本国免进口税，读不到国籍时两项都扣；按税后收入降序。缺税率按 0 估算、缺买单、买盘连 1 件都吃不下都要单独标注。价格有「按照市场价 / 按照最优价」两档（`goods:pricing`，默认市场价），**只对四种成品提供**，原材料不显示这排按钮、始终按市场价：市场价 = 该国当前所选品质的最低卖单价（原口径）；最优价 = 同商品在该国市场各品质挂单价 ÷ 品质 取最小比值，再乘回所选品质（`goodsOptimalPrice()`，例 Q1 0.4 / Q2 0.9 / Q3 0.99 / Q4 1.2 / Q5 1.55 → 最小比值是 Q4 的 0.3，Q5 的最优价 = 0.3 × 5 = 1.5）。最优价只要求该国至少有一档同商品挂单，所选品质本身没有挂单也可以推算，行内标「该品质无挂单，按最优价推算」；推导过程（取值档位、当前最低挂单）写在悬浮说明里。两档都用同一个税后收入排序，切换后整表重排。
- **市场搜索**：「各国市场」标题下有搜索框，按法币代码 / 中英文国名子串过滤（不分大小写，只切显示、不重排、不重新请求）；流亡政府那一栏一起过滤。排名与「最优」高亮按过滤前的顺序算（筛掉第一名不会让第二名变成最优），全部被过滤掉时提示「没有匹配」。
- **税费折金**：`sellRateFor` 优先，缺买单退回 `rateFor`；两个方向都没有则为 `null`，按折金列排序时永远最后。最低工资税金 = 工作税 ÷ 100 × 税前最低工资 × 汇率。
- **工业综合排序**：先按「工业区 + 资源产区 + 物产」凑齐的项数分档，同级按（工业区 + 资源产区 + 物产加成）×（1 − 污染%）降序，再按地区名。物产 5% / 15% / 30% 折算 0.5 / 1.5 / 3 分。手动排序只提供综合 / 物产 / 污染 / NPC。
- **税费综合排序**：增值税 + 进口税升序 → 最低工资税金（折金）升序 → 进口税 → 国名，同值兜底方向固定。
- **工作岗位**：进入子面板即遍历 `fxFeed.ensureCountries()` 的全部国家（3 并发 + 60ms 间隔），每国最多 10 页、整轮硬上限 300 次请求，按岗位 id 去重后统一按税后 `net_value` 折金降序，不提供其它排序；缺汇率沉底，同价按法币净薪、公司名兜底。抓取期间状态栏显示「已读 X/Y 个国家 · N 条」进度，完成后只报「符合条件 N 条」，不报页数；N 超过 50 时列表只渲染前 50 条。「更新于」取本轮读过的页里最旧的一份缓存时间。折金口径同税费：`sellRateFor` 优先，缺买单退回 `rateFor`。
- **工作翻页提前停止**：接口按薪资降序返回；门槛默认 1 金（空值 / 非法值也回退到 1），逐页抓时某页最低折金薪资已低于门槛就不再请求该国后续页（汇率缺失的页不据此判断）。缓存 key 只含「国家 + 页」，门槛不参与 key、只决定读到第几页（半截结果不会被当成完整列表复用，因为每轮都按页重新拼）；改门槛立即过滤已加载数据，「提前停止」在下一轮「刷新岗位」生效。
- **工作搜索 / 过滤 / 高亮**：公司类型按内置对照显示中文（空战武器工厂 / 航空公司 / 农场 / 食品工厂 / 铁矿 / 油井 / 钛矿 / 武器工厂），未知类型显示原文；顶部单框按公司类型（中英均可）、公司名、国家名、法币（代码或 id）、所有者做子串匹配，不重新请求；「仅看符合技能要求」默认勾选（玩家取消后记住），按 `economic_skill ≤ profileFeed.economicLevel`（取自 `GET /user/profile/{account_id}` 的 `economic_level`）过滤，读不到技能等级时不过滤并在状态栏提示；带金币图标的「最低税后工资」默认填 1（空值 / 非法值也回退到 1），按折金薪资 ≥ 门槛过滤，折金读不到时不算满足；当前位置的国家只就地高亮，不置顶、不参与排序；行尾箭头 `route.goto('/business/{business_id}')` 只跳转，不替玩家申请。
- **流亡政府**：`GET /statistics/country?statistic=regions` 里 `value === 0` = 已失去全部领土（`territoryFeed`，一次覆盖所有国家；要地区清单本身的地方才走 `regionFeed`）；商品与税费把它从主列表剔除、单列到最底部，名次显示 `—`、不抢「最优」高亮。查不到领土时按「有领土」处理（响应里没有该国也一样）。
- **市场页标注**：列表行 = 起价 × `rateFor`；上架表单 = 实收金额 × `sellRateFor`，币种取 `playerFeed.countryId`；「比全球最低贵多少」取 `goodsFeed.bestGold()`（跳过流亡政府与缺汇率的国家），差额不足 0.5% 显示「最低」。全球比价只在「计算商品价值」打开时做：进页 / 页面静止重扫时 `goodsFeed.ensure()` 按 10 分钟 TTL 按需补一轮，关掉该分项就只显示本国折算价。汇率按 `API_TTL.coin`（10 分钟）过期重拉，页面静止时由 60 秒本地重扫发现过期（重扫只重算 DOM，真正补拉时才发请求），补拉失败后该币种 5 分钟内不再重试（请求层另有 60 秒冷却，两者取更长的那个）。列表行只用卖单侧（`SELL`）、实收金额只用买单侧（`BUY`），两侧各自按「币种 + 方向」节流，互不牵连。
- **置顶 / 高亮**：「汇率」置顶国籍与所在国两行（同币合并，不在全局列表重复）；「市场」与「税费」只在列表内高亮（本国 / 当前位置），不置顶、不参与排序。
- **工作页折金**：`≈ 金额 [金图标]` 贴在主显示的工资数字右侧（与货币代码同一行），只按每班折算，不推算每日；不带单位与「/班」字样——「每班」已写在上面那行标题里，税前那行不做标注。汇率取卖法币换金的最优买单（`sellRateFor` / `coinBook` 的 `BUY` 方向），与商品销售、税费折金同口径；缺买单显示「暂无换汇买单」；买单深度吃不下整份工资时只在悬浮说明里提示。页面级开关复用「使用金价换算」主开关。
- **公司管理页工资折金**：`≈ 金额 [金图标]` 标在表头「工资总额每天最多 X CNY」的金额右侧，以及每个岗位行**原始薪资的下方、`实得` 的上方**（放在「实得」下面会被读成税后金额）。按「每天」折算，但标注不写「/天」——表头那句自己写了「每天」。口径是**用黄金买入这笔法币的成本**（`rateFor` / `coinBook` 的 `SELL` 方向，与商品采购一致），不是卖币换金——工资要付的是「得先花多少金买到这些法币」；缺卖单时显示「暂无换汇卖单」。金额与币种读页面文本（行按钮 `aria-label="修改工资 · 10 CNY"`、表头那句），不猜 class。行内徽标是插进「修改工资」按钮里的只读节点（`pointer-events:none`，点击仍落到按钮自己的改薪逻辑）：原始薪资与「实得」都是该按钮的子节点，没有别的插入点。招聘页的「你支付」步进器下方另有一处（表示这一个岗位每天要花多少金）：金额读 `input[aria-label^="你支付"]` 的 `value`，币种优先取 `aria-label` 括号里的代码；输入与点增减按钮都不产生 DOM 文本变化，靠 `input` / `click` 监听（玩家操作触发，不轮询）补一次重扫。
- **公司管理页产能折金**：`价值 XXXX [金图标]` 标在三处：「每班次产量 +35 谷物」区块、员工列表上方汇总「最近 7 天 +1,691」的**右侧**、每个员工行产量数字（`2 天中的 2 天 · 🌾 +231`）的**右侧**。第一处的落点分两种：**原料公司**（没有配方输入）放在产量行**下方**（另起一行、居中小字）；**成品工厂**（有「消耗 …」行）收到「+53 食物」**右侧**（同一行），把下面的位置让给成本与净收益。口径是「产量 × 该商品的**全球最低采购价**」，与面板「市场」页「采购」列一致：各国市场最低卖单价 × `rateFor` 后取最低，跳过流亡政府与缺汇率的国家（`goodsFeed.bestGold()`）。产量与 `+231` / `+1,691` 都是**件数**，后两者分别是单个员工与整家公司近 7 天的累计产出（7 天柱状各日之和），不是每班产量——差别只写在悬浮说明里，标注本身不带单位。认法是「`<b>` 数字，且它前面最近的兄弟是产物图标」：工资、最低薪资之类的 `<b>` 前面没有图标，不会被误标。产物名读图标 `alt`（「谷物」），原料（谷物 / 铁 / 燃料 / 钛）按无品质挂单 `#0` 算，成品（食物 / 武器 / 飞机 / 机票）按公司品质 `[aria-label="品质 2/5"]` 的 Q 档算。**行情按页面按需拉**：进本页（以及页面静止的 60 秒重扫）时 `goodsFeed.ensure()` 按 10 分钟 TTL 补一轮，命中缓存不发请求；这一轮与面板「市场」页、市场页标注共用同一份快照。没有数据时显示灰色「价值 —」，悬浮说明说清「正在加载 / 各国当前都没有挂单」；同时在这张产量卡末尾补一行居中的浅灰小字（`data-eh-factory-hint`）：加载中是「正在加载全球行情…」、失败是「全球行情加载失败，可在插件「市场」页点「刷新行情」重试」、各国都没挂单是「各国市场当前都没有商品挂单…」；拿到行情 / 关掉开关 / 离开页面即整行移除。
- **配方输入成本与净收益**：成品工厂的产量列里还有一行「消耗 37 谷物」（原料公司没有这一行）。这行的物料数量与名称从文本认（`^消耗\s*数量\s*物料`，图标 img 没有 alt），**成本 = 消耗件数 × 该原料的全球最低采购价**（同一套 `goodsFeed.bestGold()` 口径），标注为「成本 XXXX [金图标]」放在这一行**行内末尾**（`消耗 37 谷物  成本 0.879 ⬤`）；再在它下面另起一行「净收益 XXXX [金图标]」= 产值 − 成本（正数绿 `#86c79c`、负数红 `#e0705f` 并带 `−`，两边任一方没有行情就显示灰色「净收益 —」）。这里**不画分隔线**：产值收到上一行右侧后，输出 / 输入在视觉上已经分开。
- **仓库物品价值**：仓库弹层（`.storage-body`）里两处标注（分类徽标与总计区）都跟「仓库资产统计」——仓库页的整块统计由它控制，关掉就整块不画。这一块**不依赖**「计算商品价值」：商品单价与商品卖单由它自己拉行情来算，只开「仓库资产统计」、关掉商品换算时照常出数。行情未到时另在容量块下方补一行同样的灰字（`data-eh-storage-hint`），总计行出现后排在它下面，抓完即移除。「计算商品价值」只管仓库页之外的市场页 / 公司管理页标注。**数量走接口**（个人 / 国库 / 集团三选一，见 §2.2「仓库库存」），**单价走行情**（`goodsFeed.bestGold()`，与面板「市场」页「采购」列同口径），因此筛选、搜索、切换分类都不会改变价值。
  - 分类徽标：「食物 / 武器 / 机票 / 原料」四类，插在分组标题行「`N 堆 · M`」的后面、横线前面（同一行，横线继续撑满右侧）；接口里 `weapons` 含 `Aircraft`，与页面把飞机归在「武器」下一致。**只标这四类**（`TYPE_BY_TITLE`，没有「其他」「ETC」）——消耗品、任务道具不是市场商品，标出来只有「价值 —」。
  - 总计区：插在 `.storage-hero` 里容量块（「仓库容量」+ 进度条 + 图例）的后面、分类筛选栏上面，**纵向四行**（外层是 column 容器、每行自己 flex 换行）：第一行只放 `总资产 ≈ XXXX ⬤` = 仓库商品 + 商品市场订单 + 持有货币 + 货币挂单 + 公司建筑；第二行 `仓库商品价值 ≈ XXXX ⬤`（四类之和）与 `商品市场订单 ≈ XXXX ⬤`（见下一条）；第三行 `持有货币价值 ≈ XXXX ⬤`（钱包余额 × 卖币换金的最优买单，金币按面值）与 `货币挂单价值 ≈ XXXX ⬤`（见下一条）；第四行只放 `公司建筑价值 ≈ XXXX ⬤`（见「公司建筑价值」）。个人仓库用 `bankValue.walletSummary(allowFetch)`（玩家钱包）；看国库 / 集团（`/storage/country/{id}`、`/storage/holding/{id}`）时用 `bankValue.inventoryWalletSummary(data.wallets, allowFetch, '集团钱包' | '国库钱包')`——库存响应自带 `wallets`（`[{ currency_id, code, value }]`），**不要另读国家详情、也不要用玩家钱包**；`wallets` 为空 / 缺失一律按 0 计（可能是没钱，也可能是没权限，**不区分**），库存本身还没到才显示「—」。**任一项还没加载完就按 0 计入总资产**，数值后带 `*`，悬浮说明点名「按 0 计入 / 未计入」。总计里的 0 是有效值，显示 `0` 而不是 `—`（`goldText`）。
  - 商品市场订单：`POST /market/get/sell`（表单 `type=ALL` / `page` / `limit=100`，只认 POST）是**公开列表**（含所有人挂在交易所还没卖掉的货），**只按当前仓库实体筛选 `owner`**：个人仓库只认 `owner.type=account` 且 `owner.id = playerFeed.accountId`（账号 id 还没到就整项显示「—」并按 0 计，别把「分不清归属」画成「没有挂单」）；集团 / 国家只认 `owner.type` 为 `holding` / `country` 且 `owner.id = /storage/holding/{id}`、`/storage/country/{id}` 的 id。`country` 是挂在哪国市场，不参与归属判断。**估值 = 件数 × 全球最低采购价**（同仓库商品 / 面板「市场」页「采购」列，`bestOf`：成品按该品质档、缺档退回 `#0`），**不读挂单自己的 `value` / `market_best_price`**（那是卖家标的价，不一定能卖掉）。同一件商品同一档的多笔挂单先合并件数再折金；缺全球挂单价的进 `unpriced`、不是市场商品的进 `unknown`，数值后带 `*`、悬浮说明点名。分页按 `has_more`（没有就按 `total`）继续翻，单轮最多 20 页，某页失败就停在已读到的页并标 partial（说明里点名只读到第几页）。缓存按「页」记 60 秒，一份响应覆盖全部实体，切仓库只换筛选、不重拉。
  - 货币挂单价值：`GET /market/coin/my` 的一个响应里含玩家自己 + 有权限的集团 / 国家全部未成交挂单（`owner` 标归属，`entities` 列出可用实体），**只按当前仓库实体筛选**：个人仓库只认 `owner.type=account` 且 `owner.id = playerFeed.accountId`（账号 id 还没读到时用 `entities` 的 `self` 实体）；集团只认 `owner.type=holding` 且 `owner.id = /storage/holding/{id}` 的 id（也认 `entities` 里 `holdingid` / 实体 id 的对齐，只有一个集团实体时兜底）；国家只认 `owner.type=country` 且 `owner.id = /storage/country/{id}` 的 id（编号对不上、且响应里只有一个 `scope=country` 的实体时用它兜底，多个国家实体则不猜）。`buying_currency_id` 只是换汇目标，**不参与估值**。同一卖出货币的多笔挂单先把 `amount` 合并，再用 `bankValue.coinOrderSummary()` 折算：法币走当前最优换汇买单（`sellRateFor`，同一份 `coinBook`），金币（不在国家清单里的货币 id）按面值 1:1；**不读挂单自己的 `rate`**（那个报价不一定能成交）。缺买单的货币进 `pending`，数值后带 `*`、悬浮说明点名；买单深度吃不下整笔挂单时只在悬浮说明里提示，仍按最优价估算。账号 id 还没到（个人仓库）时整项显示「—」并按 0 计入，别把「分不清归属」画成「没有挂单」。
  - 公司建筑价值：总计区第四行，**唯一不看行情的一项**——建筑只按品质定价：**Q1–Q5 = 10 / 20 / 60 / 170 / 370 金，所有产业类型同价**（`BUILDING_GOLD`）。公司清单走三个接口：个人仓库 `GET /jobs/companies/fragment/mine`（品质在 `companies[].type.quality`，**只认游戏登录凭据，不能带专用密钥**）、集团仓库 `GET /holding/details/{id}`、国库 `GET /country/details/{id}`（后两者品质直接是 `companies[].quality`；国家详情与银行页共用同一份缓存，见 §2.2）。**只按当前页面实体取自己的公司**，不读 `ownerType` / `ownerId` 二次筛选（接口本身就是「我的 / 本集团的 / 本国的」）。载荷里还没有 `companies`（还没读到 / 读失败）时整项显示「—」并按 0 计入总资产，**别画成「没有公司、0 金」**；`companies` 为空数组才是真的没有公司（显示 `0`）。品质读不到（缺字段或超出 Q5）的公司进 `unknown`、数值后带 `*`、悬浮说明逐家点名。悬浮说明逐家列「公司名（产业中文名）Q + 品质 = 金」。
  - 成品的品质按接口的 `quality` 查挂单价，查不到该档只退回 `#0`（原料档），**不借用别的品质**；因此可能有一部分件数没算进总价，此时数值后带 `*`、悬浮说明逐条/逐类点名（「另一 83 件没有同品质的全球挂单」「不在比价范围 11 件」）。
  - 徽标与总计行里，「价值 / 仓库商品价值」用浅灰 `#93a1b5`、数字用金色 `#e8b14a`，两段各是一个 `span`；没有数据时整块转灰 `#8a97a8`（「价值 —」「总价值 —」，悬浮说明区分「正在读取」「读取失败」「没有行情」「仓库是空的」）。
  - 请求时机：只在弹层出现 / 切换仓库（URL 变化）/ 凭据晚到时读一次库存、货币挂单、商品市场卖单与公司清单，60 秒内复用缓存；页面静止的 60 秒重扫只重算本地 DOM、**不发请求**；失败冷却 60 秒。全球行情另走 `goodsFeed.ensure()`（10 分钟 TTL，只在「仓库资产统计」打开时调）：分类徽标与总计区的商品两项都由这一块自己拉行情与卖单，关掉商品换算也照常算。挂单与卖单都是覆盖全部实体的响应，切实体只换筛选、不重拉；公司清单三个实体各一个 key，切实体才重读，国库那一份与银行页共用。仓库是弹层、可用快捷键在任何页面打开，所以不按路由判断，靠 `.storage-body` 是否在场决定画不画，关闭即整块移除。
- **银行钱包折金**：银行页（`.bank-modal-body` 在场）里两处标注。**金额走接口**——自己的银行页（`/bank`）用 `playerFeed.wallet`（`getuser` 的 `wallet`：货币 id → 金额，只留持有中的项）；看某个国家的银行页（`/country/{id}/bank`）用 `GET /country/details/{id}` 的 `wallet`（`[{ code, amount }]`，见 §2.2「国家详情」），页面上的余额属于国库，拿玩家自己的钱包会算错。**汇率走行情**（`coinBook` 的 `BUY` 方向 = 卖法币换黄金的最优买单，与商品销售、税费折金同口径）。
  - 标题旁：`总价值 ≈ XXXX ⬤` 追加在「货币清单」的标题 div（`span.truncate` 之后）；「总价值」浅灰 `#93a1b5`、数值金色 `#e8b14a`，没数时整块转灰 `#8a97a8`（`总价值 —`）。标题行自带 uppercase + `tracking-[0.16em]`，徽标必须显式覆盖 `text-transform:none` 与 `letter-spacing:0`。
  - 卡片：`≈ XXXX ⬤` 追加在金额胶囊 span 之后（同一 flex 行）；金额胶囊是行内最后一个纯数字 span，它前面的两个叶子 span 是名称与代码（金币卡的代码列写「金币」）。缺买单显示灰色 `—`；还没拉到（含失败冷却）这一轮不画。**金额为 0 的货币（页面金额或钱包余额任一为 0）整块不画**：不插徽标、不进总值明细，按 0 计入总值。
  - 金币卡（代码列是「金币」/`Gold`）按面值 1:1 计入总值，不查行情、不插徽标。
  - 配对：钱包项先按货币 id 对卡片（id 来自 `wallet` 的 key），再按币种代码（国家详情的钱包只给 `code`），对不上再按金额相等兜底；一个钱包项只配一张卡。货币 id → 代码的映射来自 `fxFeed.ensureCountries()`：卡片代码反查 id，国家钱包的代码也靠它反查 id。
  - 总值里有未折算项时数值后带 `*`，悬浮说明逐条点名（没有汇买单 / 买单还没拉到 / 未识别货币），并列出每个币种的「金额 × 单价 = 金」。
  - 请求时机：只在弹层出现 / 凭据晚到时读一次钱包（10 秒缓存）或国家详情（`API_TTL.countryWallet`，60 秒），换汇挂单按 `API_TTL.coin`（10 分钟）过期才补，按币种节流 60 秒、失败后该币种 5 分钟内不再补（请求层另有 60 秒冷却，取更长的那个）；页面静止的 60 秒重扫只重算本地 DOM。银行是弹层，不按路由判断，靠 `.bank-modal-body` 是否在场决定画不画，关闭即整块移除。仓库弹层的「持有货币价值 / 总资产」在个人仓库复用 `walletSummary()`（同一份玩家钱包、同一套缓存，不额外发请求），看国库 / 集团时用 `inventoryWalletSummary()`（库存接口自带的 `wallets`，同样不额外发请求，见 §2.3「仓库物品价值」）。
- **产量行与消耗行的中缝**：这两行都是游戏自己的 inline-flex、各自整体居中，左列（「+53 食物」/「🌾 消耗 37 谷物」）宽度不同就会让「价值 / 成本」的接缝错开。做法是**只调我们徽标的宽度**（`alignPair`）：先量两行左列宽 a、b 与两个徽标的内容宽，取共同基准宽度，谁左侧窄就给它的徽标补上 `|a − b|` 的透明宽度，使两行的接缝落在同一条竖线上（内容仍贴接缝，`justify-content` 不变）。**不要为此给游戏的这两行或其子元素写 inline style**。
- **折金展示顺序**：凡折算成黄金的展示统一「数值在前、金图标在后」（页面徽标、面板列表、悬浮说明一致）。间距分两套实现，别混用：面板内用 `.eh-gold-ico`（左边距写在 `STYLES` 里），页面注入用 `buildGoldIcon(px)` 的内联尺寸 + 一个空格文本节点——页面徽标在 Shadow DOM 之外拿不到 `STYLES`，不能依赖 `.eh-gold-ico`（见 §3 第 3 条）。唯一例外是「最低税后工资 ≥」输入框的前缀图标，它属于控件装饰而不是数值。说明词与数值分两段配色只出现在「仓库分类徽标（价值）」「仓库总计行的各项（总资产 / 仓库商品价值 / 商品市场订单 / 持有货币价值 / 货币挂单价值 / 公司建筑价值）」与「银行总价值」：词浅灰 `#93a1b5`、数值金色 `#e8b14a`，不要整块同色；产能折算的「价值 / 成本 / 净收益」是单段文本，颜色只随正负（收益绿 `#86c79c`、亏损红 `#e0705f`）走。
- **聊天消息与 HUD 时间**：游戏按**游戏墙钟**（实测为 UTC）显示时间——消息节点是 `span[title]`，`title` 写「2026年12月2日 01:07」，与消息对象的 `timestamp` 对得上（1796173656 = 2026-12-02 01:07:36Z）；HUD 是「第 N 天 · DD/MM · HH:MM:SS」（`02/12` 是日 / 月）。开关打开时：
  - **偏移从 HUD 实测**，不写死「游戏 = UTC」：读 HUD 的 `HH:MM:SS` + `DD/MM` 与 `Date.now()` 比出「游戏 − 本地」的分钟数并记住（容差 2 分钟，避免 HUD 的秒级误差让显示抖）；HUD 只有 `DD/MM`、没有年份，年份按本机 UTC 年再加「相差半年」修正。**顺序不能反**：`paintAll()` 先 `paintHud()`（读原文 → 记偏移 → 写本地），再处理消息列表；HUD 一旦被改写就不再是游戏原文，之后的判断一律用记下的偏移。HUD 还没读到时按「游戏是 UTC」兜底。
  - **消息正文** = 本地 `HH:mm`；不在本地「今天」的消息补日期，写成 `MM-DD HH:mm`。正文不加「次日 / 前日」这类字眼（聊天列表本来就只显示时分，多出来的字反而让人怀疑时间算错）。`title` 换成「本地时间 …（游戏原始时间 …）」。玩家与游戏同一时区、且消息就在今天时正文与原文相同，不改写。
  - **通知列表**（`/zh-CN/notifications`，`ul.notifications-modal-list time[title]`）：节点正文只有 `HH:mm`、日期在 `title`（「2026年12月2日 09:51」），与聊天消息同格式，复用同一套换算。这边**一律**写 `MM-DD HH:mm`（格式跟随「日期格式」开关）：它的分组标题「今天 / 昨天」代表**游戏日**（游戏按 UTC 换日），只写时分看不出本地是哪天。**分组标题不动**，也不移动 `li`——那是 React 受管的，移动会与列表重渲染打架（勾选 / 标记已读 / 删除都会把节点插回去）。
  - **日期格式**由「日期格式 YYYY-MM-DD」开关决定（默认**开**——游戏默认的 `DD/MM` 对中文玩家不友好）：开 = `MM-DD`（`YYYY-MM-DD` 的顺序，页面里只精确到月日、不展示年），关 = 沿用游戏的 `DD/MM`。HUD 日期与消息跨日时补的日期用同一套格式；`title` 里的完整日期也跟着走（开 = `YYYY-MM-DD`，关 = 中文 `YYYY年M月D日`）。**它与「根据本地时区显示时间」互相独立**：时间本地化关掉时 HUD 时钟保持游戏原文，日期仍按这个开关重排（用游戏日期，只换顺序）；两个都关掉才整块停止并把改过的节点还原。切换格式后要清掉 HUD 的「上次写入日期」记录才会按新格式重画（时钟的写入记录必须保留，否则会把本地时钟当游戏原文再叠一次偏移）。
  - **HUD** = 本地时钟，**精度跟随原文**（桌面版只有 `09:11`、移动版是 `08:02:31`；原文没有秒就不补 `:00`），日期同步成本地日期（跨日时进 / 退一天），格式见上一条；「第 N 天」是游戏内天数，不动。桌面与移动两套布局的 HUD 可能同时在 DOM 里（隐藏那份也在），**两套都要改**，只改第一个会让玩家看到的那份没变；时钟 / 日期不保证在「第 N 天」的直接父级，向上最多找 3 层，且不限定 tag（可能是 `div` / `time`）。偏移计算在「原文没有秒」时用本机秒补位，并对结果按 15 分钟取整（时区偏移都是 15 分钟倍数，也能吸收读取误差）。
  - HUD 每秒由 React 重渲染，观察器收到后**立即补写**（不走 150ms 防抖，否则能看到一闪而过的游戏时间）；写前先比对上次写入的值，不空转。HUD 晚于插件启动才渲染时低频重试查找（10 秒一次、最多 30 次），找到即停。
  - 只认中文界面的时间格式（与「税后工资」等其它模块只认中文文案一致），认不出不动；改写只发生在消息时间 `span` / 通知条目 `time` 的文本与 `title`、HUD 的时钟与日期两个 `span` 的文本上，原文按元素记在 WeakMap 里，关开关 / `destroy()` 立即还原（见 §3 第 3 条的例外）。

## 3. 硬约束

1. **单文件交付**：唯一安装产物是 `eclesiar-helper.user.js`。不要引入构建链、包管理器或运行时依赖，确有需要先征得用户同意。`eclesiar-helper.meta.js` 只放元数据（供油猴 `@updateURL` 拉版本号），不是安装产物，头部信息必须与主脚本一致。

2. **插件自己的 UI 一律在 Shadow DOM 内**：新增界面挂在 `dom.shadow` 内，样式写进 `STYLES`（类名 `eh-` 前缀），几何位置可用 inline style；页面级注入只走第 3 条的白名单。

3. **页面级注入仅限白名单**（目前只有 `marketBadge`、`regionJump`、`workGold`、`wageGold`、`factoryValue`、`storageValue`、`bankValue` 与 `chatTime`），且必须同时满足：
   - 只在对应页面 / 提示存在时挂载，离开页面立即整块移除；
   - 只追加插件自己的只读节点，不改游戏原有节点、文本、按钮与事件，不接管点击；
   - 样式内联或在该节点的 Shadow DOM 内，不注入全局 CSS；
   - 受面板开关控制，`destroy()` 必须清干净。
   目前唯一的例外位置：`wageGold` 的行内徽标插在游戏的「修改工资」按钮**内部**（原始薪资与「实得」是该按钮的子节点，没有别的插入点），节点仍是只读、`pointer-events:none`、不改按钮自身的属性与事件。
   `chatTime` 需要改写显示，因此例外地**改动**消息时间 `span`（含通知列表的 `time[title]`）的文本与 `title`、HUD 的时钟与日期两个 `span` 的文本，以及报纸页四处日期节点的文本（改时间不可能不动文本）：只动这几个节点，原文按元素（刊头那段是文本节点）记在 WeakMap 里，关开关与 `destroy()` 立即还原；不改布局、不接管事件，React 重渲染写回原文后由观察器立即补写。
   新增任何页面级注入，先在本节登记再写代码。

4. **资源必须可回收**：监听器用 `on(...)` 注册；功能内的定时器、订阅用 `ctx.onDestroy(...)` 登记。新增资源时同步检查 `destroy()` 是否覆盖。

5. **数据与隐私**：不读取 Cookie 值，不上报任何数据，日志不打印玩家数据。允许读取的范围只有：
   - 登录 JWT：只从游戏发往 `api.eclesiar.com` 的请求头里捕获，仅存内存，不落盘、不打印、不上报；
   - 账号字段：只读账号 id（`getuser` 的 `id`，仅用于拼公开资料地址）、国籍 id（`nationality.id` / `nationality_id`）、当前所在国 id（`region.country.id`）、最大体力（`energy_bars.max_energy`，仅用于面板「市场」机票的体力消耗与体力成本）与钱包余额（`wallet`：货币 id → 金额，只留持有中的项，仅用于 `bankValue` 折金），统一走 `playerFeed`（10 秒缓存）；经济技能单独走 `GET /user/profile/{account_id}` 的 `economic_level`（`profileFeed`，10 秒缓存），只存内存、不展示原值、不落盘、不打日志（钱包金额与页面显示同源，只在悬浮说明里按币种列示）；
   - 仓库库存：`GET /account/inventory`、`GET /country/{id}/inventory`、`GET /holding/{id}/inventory`，只取每项的 `name` / `quality` / `amount`，国库 / 集团响应另取 `wallets` 的 `currency_id` / `code` / `value`，都用于本页折金；只存内存（`apiCache` 60 秒），不落盘、不展示明细、不打日志（调试日志只报商品名与品质，不报数量与玩家信息）；
   - 国家详情：`GET /country/details/{country_id}`（公开资料），只在看别国的**银行页**或**国库仓库**时调，只取 `wallet`（`[{ code, amount }]`）用于折金、`companies` 的 `name` / `type` / `quality` 用于建筑价值；只存内存（`apiCache` 60 秒），不展示明细、不打日志；
   - 公司清单：`GET /jobs/companies/fragment/mine`（账号自己名下的公司，**必须用登录凭据**，带专用密钥读不到）、`GET /holding/details/{holding_id}`（集团）与上一条的 `GET /country/details/{id}`（国库，只多取 `companies`），只在仓库弹层出现时调，只取每家的 `name` / `type` / `quality` 用于建筑价值，不取员工、工资、库存与钱包；只存内存（`apiCache` 60 秒；国家详情那一份与银行页共用），不落盘、不打日志；
   - 货币市场挂单：`GET /market/coin/my`（必须用登录凭据），只在仓库弹层出现时调，只取 `offers` 的 `selling_currency_id` / `amount` / `owner`（`id` / `type`）与 `entities` 用于按当前页面实体筛选与折金，不取对手方、不展示明细、不打日志；只存内存（`apiCache` 60 秒），不落盘；
   - 账号接口固定 `POST /account/getuser`（当前登录账号），必须传 `{ login: true }`：只认游戏登录凭据，带专用密钥会 401；`/account` 是按 `account_id` 查别人，不要用；响应里的 `bearer` 必须忽略。
   唯一允许落盘的凭据是玩家在「设置」页主动生成 / 粘贴的**专用 API 密钥**（`eclesiar_prod_…`，`localStorage` 键 `eclesiar-helper:api-key`），插件请求优先用它；不得打印完整密钥，不得发给任何第三方。
   `sessionStorage` 只允许 `eh:market-intent`（跳转意图，10 分钟过期，消费后立即删除）与 `eh:debug`（地址上出现过 `eh-debug=1` 后置位，供 SPA 跳转丢 query 后继续打印调试日志）。其它持久化一律不允许。

6. **不做影响公平性的自动化**：不自动点击游戏控件、不提交表单、不下单、不轮询接口、不多开、不绕过验证；只做展示、计算与玩家主动触发的操作。
   允许的自动行为只有下面两个，且必须同时满足「玩家显式触发或确认、只读公开接口、有硬上限、可随时关闭、`destroy()` 清理」：
   - `fxAuto`（跟「使用金价换算」主开关，`localStorage` 键 `eclesiar-helper:marketBadge`，**默认开启**）：只在启动后延迟 3 秒预抓一次汇率，凭据晚到时由 `apiClient.onAuth` 补一次；**只抓 `'BUY'` 一侧**（卖法币换黄金，页面标注都只吃这一侧），请求量是「币种数」而不是两倍，另一侧由商品行情定价与「汇率」面板按需补。`destroy()` 取消定时器，不常驻、不轮询。商品行情不在这里抓——它由下面第三种入口按页面按需加载。
   - `marketJump`：只在玩家从面板点「去市场」后运行，落地时读 `sessionStorage` 意图并点一次游戏自己的筛选按钮；只认文本或图标 `alt` 完全相等的可点控件（`button` / `role=button|tab|option` / `cursor:pointer`，不认 `div` / `span`——顶栏资源位也有同名文字；带 `href` 的链接一律不点），每个阶段（展开筛选 / 选分类 / 选品质）最多重试 10 秒，点不到就放弃并清掉意图。
   另有第三种、**不属于「自动行为」**的读取入口：`ctx.onShow`（面板每次打开 / 切到某标签时补读一次，命中 TTL 就不发请求）。`storageValue` 的库存、货币市场挂单、商品市场卖单与公司清单接口同理：只在仓库弹层出现、切换仓库实体（URL 变化）或凭据晚到时读一次，60 秒内复用缓存，页面静止的重扫不发请求——它不是定时刷新，也不能被别的功能借去当轮询。它由玩家操作触发、与点一次「刷新」等价，没有定时器，也不在后台跑；不要拿它当「定期刷新」用，更不要在它之外再加轮询。面板静止时的数据更新由玩家切标签 / 点刷新驱动。`bankValue` 的钱包余额同属这一档：只在银行弹层出现或凭据晚到时读一次（10 秒缓存），不另起轮询；看别国的银行页时改读 `GET /country/details/{id}`（60 秒缓存），同样只在弹层出现 / 凭据晚到时读一次。仓库弹层的总计行也要货币部分（`bankValue.walletSummary()`），个人仓库读的是同一份 `playerFeed.wallet`；看国库 / 集团时直接用库存接口自带的 `wallets`（同一次库存请求，不额外发请求），同样只在弹层出现 / 凭据晚到时读一次。

  `marketBadge` 另有一个 **60 秒本地重扫**（仅商品市场页、仅前台标签页）：重扫本身只重算本地 DOM、不直接发请求；只有它发现汇率已过 10 分钟 TTL 时才补拉一次，补拉失败后该币种 5 分钟内不再试（请求层另有 60 秒冷却，取更长的那个）。它是「检查 + 重绘」的定时器，不是轮询——没过 TTL 就不发请求。没有它，页面静止时「缓存过期后重拉」永远等不到触发，因为平时的扫描只由页面 DOM 变化驱动。`workGold` 在游戏工作页、`wageGold` 与 `factoryValue` 在公司管理页、`storageValue` 在仓库弹层、`bankValue` 在银行弹层有同样的 60 秒本地重扫，规则与节流一致（`bankValue` 只有换汇买单按 10 分钟 TTL 与按币种 60 秒节流补拉）。`marketBadge` / `factoryValue` / `storageValue` 的重扫还负责「计算商品价值」打开时的全球行情（`storageValue` 在「仓库资产统计」打开时也拉）：调 `goodsFeed.ensure()`，命中 10 分钟缓存就一个请求都不发，过期才补一轮——等价于玩家点一次「刷新行情」，属于按需读取而不是轮询。

  新增周期性请求或自动点击前，先改本节。

7. **扩展只走功能注册表**：新模块用 `features.register()`（工商子面板用 `registerBusinessPane()`），不要改面板外壳或硬编码标签页。

8. **版本号四处同步**：`eclesiar-helper.user.js` 的 `@version`、同文件 `const VERSION`、`eclesiar-helper.meta.js` 的 `@version`、`README.md` 的「当前版本」。四处只在**要发版的版本分支**上一起递增，且分支内始终保持一致；不含插件本体内容的改动（文档、脚本、纯注释）不动版本号。版本号由玩家确认后才递增。
   **版本分支内的提交与合并不再递增版本号**：从 `main` 迁出并确定版本号（如 `v0.2.10`）之后，该分支上的所有提交、以及合并回 `main` / 合并别的分支进来，都沿用这个版本号，只在下一个版本从 `main` 重新迁出时才向上递增一次。
   README 的版本行必须保持 `当前版本 **vX.Y.Z**` 这一格式，`scripts/release.sh` 按它校验。

9. **更新源固定**：`@updateURL` / `@downloadURL` / 设置页「安装更新」都走 jsDelivr `CDN_RAW`；备源顺序固定为 JSDMirror `MIRROR_RAW` → JSDMirror 备用域名 `MIRROR_CN_RAW` → `REPO_RAW`。设置页对 `UPDATE_META_URLS` **并行**请求并取最高 `@version`（`eh_t` 时间戳只绕得开边缘节点缓存，中间层对分支的解析缓存仍会滞后到小时级，所以单个源落后不会漏更新）。油猴只支持一个 `@updateURL`，自动更新通道只能是 jsDelivr；镜像不主动刷新，等它随自身缓存过期追上。改名或迁移仓库时，`REPO_URL` / `CDN_RAW` / `MIRROR_RAW` / `MIRROR_CN_RAW` / `REPO_RAW` / `UPDATE_META_URLS` / `UPDATE_INSTALL_URL` / `UPDATE_INSTALL_MIRROR` / `UPDATE_INSTALL_FALLBACK` 与 README 里的安装链接必须一起改。

## 4. 目录与命令

```
eclesiar-helper/
├── eclesiar-helper.user.js   # 脚本本体（唯一安装产物）
├── eclesiar-helper.meta.js   # 只有元数据，供油猴检查更新
├── README.md                 # 给玩家看的安装 / 功能一览
├── AGENTS.md                 # 本文件
├── docs/
│   └── data-cache.md         # 数据访问层机制说明（现状：分层、TTL、缓存、订阅、调试）
└── scripts/
    └── release.sh            # 发布辅助：版本校验 + 刷新 jsDelivr 缓存（不是安装产物）
```

`dev/`（本地调试页）、`backups/`、`.playwright-cli/` 已被 git 忽略，不要提交。仓库不提供测试页，也不含任何镜像刷新密钥（不要重新引入）。

```bash
node --check eclesiar-helper.user.js   # 语法检查
node --check eclesiar-helper.meta.js   # 元数据语法检查
git switch -c v<新版本> main            # 版本分支：从 main 迁出（流程见 §7）
scripts/release.sh                     # 合并推送后刷新 jsDelivr 缓存（流程见 §7）
```

调试日志：游戏页地址后加 `?eh-debug=1`。需要假数据时，在 `dev/` 里写一个替换 `window.fetch` 的本地页面，验证完即弃，不入库。

## 5. 代码组织

`eclesiar-helper.user.js` 按以下顺序分节，新增代码放到对应区段：

1. 常量与工具
2. 状态
3. 样式（`STYLES`）
4. 外壳（`createShell` / 兜底样式）
5. 悬浮球（定位 / 拖拽 / 点击）
6. 面板（定位 / 开合 / 标签页）
7. 路由钩子（`route`：包装 `pushState` / `replaceState`，订阅变化，`goto(path)` 跳转）
8. 对外 UI 控制（`publicUi`）
9. 内置功能（`fx` / `goods`（含 `goodsSnapshot`、`regionFeed`、`territoryFeed`）/ `convert` + `fxAuto`（金价换算开关与启动预抓汇率）/ `marketBadge` / `workGold` / `wageGold` / `factoryValue` / `storageValue` / `bankValue` / `regionJump` / `marketJump` / `business` / `about`，版本检查在 `about`）
   - `9.0 数据访问层`：`apiCache`（请求层）与 `API_TTL` / `API_COOLDOWN` / `API_COOLDOWN_429` 常量；`9.1` 起才是请求出口 `apiClient` 与各功能
10. 启动与销毁
11. 公开 API

### 5.1 路由跳转

- 跳转必须把 `history.state.idx` 加一再 `pushState`，否则 React Router 认为 idx 没变、忽略这次 `popstate`，页面不重渲染。
- 同一路由只换 id（`/market/17` → `/18`、`/monetary-market/2` → `/3`）时组件不会重新挂载，走 `detour()`：先 push 到 `/{语言}/dashboard` 卸掉当前页，用 MutationObserver 数到 30 个节点增删（或 600ms 兜底）后立即 `replaceState` 到目标。两段都是结构变化，都会重渲染，全程不刷新，中转页不留在历史里。
- 换完不再回头校验 URL（目标若是玩家所在国，游戏会自己把地址改成 `/market`，校验会误判成失败再刷一次）。两段里任一段没生效才整页跳。
- 结构变化的跳转（`/market` → `/market/17`、市场 ↔ 货币市场）直接 `pushTo()` 走 SPA。
- `goto` 自动补当前路径首段的语言前缀（如 `/zh-CN/market/12`）。

### 5.2 外壳与样式

- 宿主是 `body` 下一个 0×0 的 `position: fixed` 容器，不占布局、不挡点击（子元素单独开 `pointer-events`）；容器被移除时自动重新挂载。
- 样式表优先用 `adoptedStyleSheets` 注入，规避站点 CSP 对内联 `<style>` 的限制；不支持构造样式表、回退 `<style>` 又被 CSP 拦截时，写入一段最小内联样式（CSSOM 不受 `style-src` 限制）保证入口可见可点，并在控制台告警。
- 悬浮球位置按视口比例保存，缩放后按比例还原；面板未固定时跟随悬浮球，固定后保留绝对位置。`resize`、`ResizeObserver`、`visibilitychange` 三路都会重新约束（后台标签页可能暂停事件与渲染回调）。
- 键盘 / 焦点：Shadow DOM 内用 `dom.shadow.activeElement`，不要用 `document.activeElement`；`Esc` 只在事件路径命中插件时接管，避免抢游戏按键。
- 面板内容高度变化后调用 `ctx.ui.reposition()`，否则会沿用旧的高度缓存。

### 5.3 布局留白

- `.eh-body` 只负责滚动，不设 padding；`.eh-pane` 统一 14px（窄屏 12px）。留白归功能页自己管。
- 工商页用 `.eh-biz-shell` 覆盖成 `padding: 10px 14px 14px`（窄屏 `8px 12px 12px`），二级标签因此能贴着一级标签。`.eh-biz-shell` 有 `overflow: hidden`，**不要用负边距**贴边（会被裁掉半行）。
- 「顶部固定、只有列表滚」的页面统一用 `.eh-pane--stick` + `.eh-stick-head` + `.eh-stick-bar` + `.eh-stick-scroll`（汇率 / 市场 / 工业）：pane 变 flex 列并撑满内容区，头部 `flex: none`，`.eh-stick-bar` 放不随列表滚动的区块标题（如「全球汇率」「各国市场」），滚动区 `flex: 1 1 auto; min-height: 0; overflow-y: auto`，滚动区的直接子项必须 `flex: none`（否则会被压缩成溢出而不是滚动）。`.eh-pane--stick` 只写 `display: flex`，flex 与 `min-height` 由 `.eh-body > .eh-pane.eh-pane--stick` / `.eh-biz-body > .eh-biz-pane.eh-pane--stick` 补——不要把 `display` 提到高特异性，否则会压掉 `.eh-pane[hidden]`。
- 工商子面板的 pane 本身没有 padding，固定头与滚动区直接挂在 pane 下；不要在外面再包一层 `.eh-section`，否则滚动区会失去 flex 容器、内容被裁而不是滚动。
- 税费页把滚动交给内部列表：`.eh-tax-pane` + `.eh-tax-scroll`，并用 `.eh-biz-body > .eh-tax-pane { flex: 1 1 auto; min-height: 0 }` 顶掉 `.eh-biz-body > .eh-biz-pane { flex: none }`。不要在工商页多出色带。

### 5.4 数据访问层

- 请求层缓存只有 `apiCache` 一层：key 由 `apiCache.key(path, params)` 生成（接口 + 排序后的参数），数据层只保存由载荷派生的结构，功能层不再自己写接口缓存。
- 两个动作不能混用：按钮 / 手动刷新一律 `refresh`（绕过 TTL，失败保留旧值并标 `stale`），批量的进度与失败计数由功能层自己按并发跑（`apiCache` 不提供批量入口）；只有凭据变化（生成 / 移除密钥、401）、`destroy()` 与「明确丢弃旧数据」才 `invalidate(prefix)` / `clear()`。
- 判「要不要发请求」一律用 `apiCache.fresh(key)`：`peek` 只看「有没有这条」，过期条目会被它当成命中，硬上限计数、要不要重拉的判断都会失真。
- 不加 `force` 布尔：功能层直接调用 `refresh`，不要把「要不要绕过 TTL」包装成参数往数据层透传。页面级 key（国家清单 / 税率）由 `fxFeed.loadCountries(mode)` / `ensureTaxes` / `refreshTaxes` 两个入口分派。
- `refresh` 不传 `opts` 时沿用该 key 上次登记的 `ttl` / `empty` 谓词 / `namespace`；新增 key 时仍然要显式传 `opts`。
- 「更新于」一律取**这屏里最旧的一份数据时间**（`coinBook.oldestAt` / `regionFeed.atOf` / `goodsSnapshot.updatedAt`），不要用「本轮结束时刻」冒充新鲜度；`goodsSnapshot.checkedAt` 只用于「多久后再自动拉一轮」的调度。
- 数据源在「这一批 key 全部命中、且都没过期」时要走快路径：直接从缓存条目拼装展示结构，**不要再逐个 key 走一遍 `ensure` 与并发间隔**。否则界面会出现一轮根本不发请求的假进度（汇率面板曾每次进页都显示「正在拉取挂单」，45 个币种白等近 1 秒；工业页曾逐国 `ensure` + 60ms 间隔空转一轮）。判断用 `coinBook.ready(id)` / `regionFeed.get(id)` 这类「底层 key 是否 fresh」，不要用 `peek`。
- 共享请求不透传调用方 `signal`：取消只表示「不再发起新 key」，已发出的请求不 abort（超时由 `apiClient.call` 的 10 秒负责）。
- 空结果（无挂单 / 无地区 / 空岗位页）是有效缓存，用 `opts.empty` 标记；错误不写入缓存，只记失败时间用于冷却（`NO_TOKEN` / `UNAUTHORIZED` 不冷却，429 冷却 5 分钟，其余 60 秒）。
- `apiCache` 不轮询、不起定时器，只被动响应 `ensure` / `refresh`；调试统计用 `?eh-debug=1` 或控制台 `EclesiarHelper.cache.stats()`。
- **数据变更通知**：`apiCache.watch(test, fn)` 是 key 级订阅（`test` 为前缀字符串或谓词），写入 / `invalidate` / `clear` 后按帧合并派发；数据源各自暴露值级订阅（`playerFeed.watch(fn)` 给解析后的结构）。约定：
  - 界面只订阅 + 重绘，不再自己在多个时机 `ensure()`（那正是「各页刷新时机不一致」的来源）；
  - 回调里**只读数据**，不要再发起请求，否则容易自己触发自己（`render` 只读）；
  - 高频写入（如一轮 45 国 × 2 侧）靠 `emitKey` 的 rAF 合并，不要绕过它直接调 `fn`；
  - 订阅一律挂到 `ctx.onDestroy`（页面级注入挂到 `stop()`），`destroy()` 后 `stats().watchers` 必须为 0。
  - 通知解决「数据变了告诉谁」，不解决「什么时候去问」。**面板功能**里的「什么时候问」只允许两个入口：`ctx.onShow`（标签被显示，命中 TTL 就不发请求）与面板上的刷新按钮；不要在 mount / onShow 之外再零散 `ensure()`，也不要再用 MutationObserver 盯 `hidden` / `is-open` 之类去复制 `onShow`。**页面级注入**（`marketBadge` / `workGold` / `wageGold` / `factoryValue` / `storageValue` / `bankValue`）不受上述入口约束，按 §3 第 6 条第三档走：只允许「页面 / 弹层出现、切换实体（URL 变化）、凭据晚到」这几种玩家操作触发，外加 `marketBadge` 的 60 秒本地重扫（其余页面的重扫不发请求）。唯一的数据驱动补读是 `apiClient.onAuth`（首次捕获登录凭据），每次凭据变化只触发一次，用来兜住「面板先开、凭据后到」；它不是定时器，不能据此再加别的自动触发。
  - `ctx.onShow` 会在面板每次打开与每次切标签时触发，回调里靠 TTL / `fresh()` 兜住，不要每次调用都真的发请求。
- 每个数据源只保存「由载荷派生的结构」（如 `coinBook` 的挂单档位、`goodsSnapshot` 的 `items` Map、税率的 `Map`），并用**缓存条目对象本身**做版本：条目换了就重新解析，不要用 `at` / 时间戳比较（同毫秒内会漏判）。
- `destroy()` 要同时 `apiCache.clear()` 与 `coinBook.reset()`；`apiCache` 用「失效代数」丢弃失效期间回来的在途结果，避免换凭据后旧数据写回缓存。

## 6. 新增功能

```js
EclesiarHelper.features.register({
  id: 'market-calc',
  title: '行情计算',
  order: 20,                 // 越小越靠前，默认 100
  mount(pane, ctx) {
    pane.innerHTML = '<p class="eh-note">…</p>';
    const off = ctx.route.onChange((path) => ctx.log('route', path));
    ctx.onDestroy(off);
  }
});
```

- `pane` 是该功能的容器，首次激活时才 `mount`（懒加载）；挂载失败会就地显示错误，不影响其它标签。
- `ctx` 提供：

| 字段 | 说明 |
| --- | --- |
| `ctx.id` / `ctx.version` | 当前功能 id、插件版本 |
| `ctx.shadow` | ShadowRoot |
| `ctx.ui` | `open / close / toggle / isOpen / resetBall / resetPanel / reposition` |
| `ctx.storage` | 按功能 id 自动加前缀的 `get / set / remove` |
| `ctx.route` | `current` 与 `onChange(fn)`，返回取消订阅函数 |
| `ctx.onShow(fn)` | 这个标签每次被显示（面板打开 / 切到它）时调用一次，用来补读数据 |
| `ctx.onDestroy(fn)` | 注册清理回调，`destroy()` 时执行 |
| `ctx.log(...)` | 带功能前缀的调试日志 |

- 可复用样式类：`eh-section`、`eh-h3`、`eh-kv`、`eh-note`、`eh-callout`、`eh-row`、`eh-btn`、`eh-btn--ghost`、`eh-links`、`eh-mono`、`eh-empty`。
- 工商子面板用 `registerBusinessPane({ id, title, order, mount })` 注册，加子面板只往 `businessPanes` 里加一项，不动一级标签。
- 注释与用户可见文案用中文。
- 控制台可用：`EclesiarHelper.ui.toggle()`、`EclesiarHelper.ui.open()`、`EclesiarHelper.features.list()`、`EclesiarHelper.route.current`、`EclesiarHelper.cache.stats()`、`EclesiarHelper.destroy()`。

## 7. Git 与发布

- 默认分支 `main` 代表「已发布 / 玩家可安装」的状态；提交信息用中文 + 类型前缀（`feat:` / `fix:` / `docs:` / `chore:`）。
- **不含插件本体内容的更新直接进 `main`**：文档、`scripts/`、`AGENTS.md` 等，不新建分支、不递增版本号、不发布。
- **要改插件本体时先与玩家确认版本**：
  1. 报出当前版本与递增后的版本，由玩家决定是否递增、递增到哪一位；
  2. 玩家确认后从 `main` 迁出版本分支：`git switch -c v<新版本> main`，并在该分支一次改好四处版本号；
  3. 之后该版本的功能与调整都提交在这个分支里；玩家明确说不递增时才直接在 `main` 上改。
- **版本分支上不主动合并、不主动推送、不跑发布脚本**。只有玩家明确表示「这个版本开发完了」才合并发布：`git switch main && git merge --no-ff v<新版本>` → `git push origin main` → 刷新缓存。版本分支保留不删（除非玩家要求）。
- 一次提交只做一件事；提交前 `git status` 确认没有 `.DS_Store`、临时脚本或无关杂物；不提交任何账号信息、Cookie、Token 或游戏内隐私数据。

**发布 = 合并回 `main` → 推送 → 刷新 jsDelivr 缓存 → 确认生效**，后两步用 `scripts/release.sh` 一次做完：

1. 四处版本号一致（脚本会校验）；更新 README「功能一览」与首部「当前版本」。
2. 合并推送。
3. `scripts/release.sh`（每次推送都要跑）。参数：`--verify` 只校验版本与 jsDelivr 当前状态；`--no-wait` 发完刷新请求就退出。
   - 脚本做的事：校验四处版本 + 两个文件 `node --check`（当前分支不是 `main` 时给警告）→ 等 GitHub raw 两个文件都返回新版本 → 刷新 jsDelivr 上两个文件的缓存 → 轮询 `@main` 直到返回新版本（轮询期间每约 90 秒自动重刷一次）。
   - **两个目标缺一不可**：只刷 `.meta.js` 会出现「提示有新版本、点安装下来还是旧的」。
   - 刷新方式：`GET https://purge.jsdelivr.net/gh/Billdex/eclesiar-helper@main/<文件名>`，无需密钥，返回 `"status": "finished"` 即成功。
   - **顺序不能反，也不能抢在 raw 前面**：先 push 再 purge（purge 回源到 GitHub raw，raw 自己有 `max-age=300`）；推送后 5 分钟内 raw 可能仍是旧内容，此时 purge 会把旧文件重新写进 jsDelivr 边缘缓存（`s-maxage=43200`），必须再刷一次才生效。脚本因此先等 raw 变新（最多约 5 分钟）再刷，并在轮询中按 `REPURGE_EVERY` 重刷。
   - **镜像不主动刷新**：JSDMirror 两个域名与 GitHub raw 等自身缓存过期追上；落后只影响手工安装 / 备用检查，不影响自动更新。发现镜像长时间落后只记录现象，不新增刷新流程。
4. 对外分享统一发**安装地址**，不要发仓库首页：首选 jsDelivr 的 `.user.js`，国内打不开时给 JSDMirror 镜像（`raw.githubusercontent.com` 在国内多被拦截，只作最后备用）。文案模板见 README 的「分享给朋友」。
5. **不要**把 `@updateURL` / `@downloadURL` 改成 tag 或 commit 地址：更新地址写死在已安装副本里，指向不可变引用会让该版本永远「已是最新」、之后再也收不到更新。tag / commit 只用于「安装更新」链接与发版自检。

## 8. 测试清单

提交前至少：

1. 两个文件都过 `node --check`。
2. 外壳：悬浮球可拖、点击开合、`Alt+E`、`Esc`（焦点在面板内）、方向键切标签；视口缩到 360 宽时球与面板都不出屏。
3. 生命周期：控制台执行 `EclesiarHelper.destroy()`，宿主、API、监听器、定时器与页面注入都消失；无残留请求。
4. 汇率：展示与排序符合 §2.3（最优价徽标、目标额度结果、深度不足时的均价、加载中不排序、结束后按买入均价升序）；国籍 / 所在国置顶两行不重复、同币合并、读不到账号时有提示且凭据晚到后自动补上；目标口径切换不发请求、清空输入不立刻回填；`destroy()` 后无残留订阅。
5. 市场：采购口径 = 挂单价 × 买币最优价（不加进口税）；销售 = 挂单价 ×（1 − 增值税 − 进口税）× 卖币最优价，本国免进口税、读不到国籍两项都扣；缺税率 / 缺买单 / 换汇深度不足都有标注；「可买 N」把同一最低价上的多条挂单件数相加（不是第一条的件数）；采购「武器 / 飞机 / 食物 / 机票」时每行多一行效益标注（武器 / 飞机「伤害倍率 X · 每倍率 Y ⬤」、食物「恢复体力 X · 每10点体力 Y ⬤」、机票「消耗体力 X（ZZ%） · 体力成本 Y ⬤」，金价写成图标；倍率按品质档 Q1–Q5 取 wiki 值、恢复体力按 Q1–Q5 = 10–50 点、机票按 40 / 30 / 20 / 10 / 0% 扣最大体力、体力成本按全球最便宜的食物每 10 点体力成本算，缺汇率、缺最大体力或全球都没有食物挂单时显示「—」，Q5 体力成本照实写 0），切品质立即重算，原材料不显示这行、列表顶部图例也不提效益值；切商品或切采购销售不重新请求；流亡政府单列且名次 `—`、不抢最优；领土整轮只打一次 `GET /statistics/country?statistic=regions`（10 分钟缓存，`value === 0` 即流亡），查不到按「有领土」处理，不能再逐国打 `/country/regions`。
6. 设置与更新：同版本「已是最新」，更高版本出现「安装更新」且指向 jsDelivr；四个源全失败时保留三个手动安装链接；`meta.js` 与主脚本 `@version` 一致。
7. API 密钥：无密钥时可生成并显示掩码；有密钥时「汇率 / 市场」请求头用 `Bearer eclesiar_prod_…`（`/account/getuser`、`/account/apikey/usage` 与个人公司清单 `/jobs/companies/fragment/mine` 例外，必须用登录凭据）；密钥 401 时只提示失效、不丢登录凭据；「移除密钥」回到登录凭据；「清除本地设置」不删密钥；用量 60 秒内复用同一份结果，来回切标签不重复请求。
8. `marketBadge`：市场页每行起价下有「≈ + 金额 + 金币」（数值在前），与采购同口径；抓过行情后补「比全球最低贵多少」（`+0.0078` / `最低`）；切品类 / 品质 / 国家后每行仍只有一个标注（单行、单品质时也要有）；上架表单「实收金额」旁金价用所在国币种与卖币方向，实时更新，且**不打开面板也能出现**；离开市场页后 `[data-eh-gold]` 归零；设置页「功能开关」即时生效；没凭据时静默不标。
9. `convert` / `fxAuto`：设置页「功能开关」只有三项——「使用金价换算」主开关（默认开）与两个分项「计算商品价值」「仓库资产统计」（默认开），关掉主开关时两个分项**一起置为关闭并落盘**（勾选框变空且不可点），重新打开主开关**不会**自动恢复分项，要用得自己再勾；加载时若主开关是关的，分项一律按关算（旧版本残留的 true 会被改写）；主开关打开时启动约 3 秒预抓一次汇率（只抓买单侧，请求数 = 币种数；凭据晚到时 `onAuth` 补一次），关掉主开关后所有页面标注与总计区立即移除、且不再预抓；只开主开关、关掉两个分项时只有货币折金生效（工作页 / 公司页工资 / 银行），不拉任何商品行情；开关状态即时持久化，`destroy()` 后无定时器与请求残留。
10. 跳转：点箭头能到 `/monetary-market/{currency_id}` 与 `/market/{country_id}`；落地后按意图点中分类与 Q1–Q5（要先展开「筛选」），点完清掉 `sessionStorage` 意图；同类页面只换 id 时走 detour（不刷新、历史不多一条 dashboard、后退回原页），失败才整页跳；找不到控件时每个阶段 10 秒后放弃，不弹错。
11. `regionJump`：只在「你当前不在该国家」时出现，按钮数与该国地区数一致；离开市场页后 `[data-eh-regions]` 归零；同一国家 10 分钟内不重复请求；流亡政府显示「该国已失去全部领土」；无凭据时静默、`onAuth` 后自动补；设置页「功能开关」即时生效。
12. 工业：打开即自动抓一轮并列出全服地区（3 并发 + 60ms 间隔），状态栏显示地区数 / 国家数 / 更新时间；默认综合排序符合 §2.3；排序标签只有综合 / 物产 / 污染 / NPC，方向记在本地；搜索按地区名 / 中英文国名 / 法币过滤且不触发游戏快捷键；子标签栏与排序 / 状态不随列表滚、不多出色带；与 `regionJump` 共用 `regionFeed`（这里要的是地区本身，不要换成统计接口）；无凭据时不发请求。
13. 税费：先汇率后领土，状态栏分阶段提示；领土只打一次 `GET /statistics/country?statistic=regions`（与「市场」共用 10 分钟缓存），不再逐国请求、也不该出现逐国进度；行内两行分组不被拆开；排序标签顺序与行内一致且无悬浮说明；默认综合先比增值税 + 进口税、同值比最低工资税金、再比进口税、最后国名；缺汇率行永远最后；顶部固定、只有列表滚；搜索按中英文国名 / 法币过滤且不触发游戏快捷键；国籍 / 所在国就地高亮不置顶；流亡政府单列；切子标签再回来不重新请求。
14. 工作：进入即抓全部国家（无国家选择框，3 并发 + 60ms 间隔，每国最多 10 页、整轮 300 次请求硬上限），去重后固定按税后 `net_value` 折金降序，缺汇率沉底；金价口径同税费（买盘优先、缺买单退回卖单）；左半边标题区公司图标放大占满两行，第一行为公司名（可截断），第二行中文产业类型 + 职位数 + 技能要求；下面两行依次是小人图标 + 雇主头像 + 名字（可截断）、地图标记 + 小国旗 + 国家（中英空格分隔）+ 地区；右列撑满整行高度，自上而下税后法币 / 折算金币 / 跳转按钮（按钮贴底）；单框搜索五类字段不重新请求；「仅看符合技能要求」默认勾选，按公开资料的 `economic_level` 过滤，读不到时不过滤并提示；带金币图标的「最低税后工资」默认填 1、过滤折金薪资 ≥ 门槛的岗位，空值 / 非法值也回退到 1，改动立即生效；设门槛后逐页抓、页内最低低于门槛就停（状态栏不提示提前停止），页内有汇率缺失时不停；无岗位国家返回缺 `data` 或 `total_records` 为 0 时按空结果处理、不报「读取失败」；门槛切换后缓存互不污染；状态栏只显示符合条件数量，不显示页数，超过 50 条只渲染前 50 条；当前位置行就地高亮不置顶；行尾箭头到 `/business/{business_id}`；抓取期间状态栏显示国家进度与已抓数量，完成后改为符合条件数量；经济技能只认公开资料的 `economic_level`，不拿 `attributes.stats.economic_aptitude` 冒充；岗位按「国家 + 页」缓存 2 分钟；改门槛只过滤已加载数据、不补抓，下一轮「刷新岗位」才按新门槛续抓（命中缓存页、只补缺失页、不整轮重抓）；「刷新岗位」绕过 TTL 重抓但不清缓存；刷新按钮与状态栏同一行；`destroy()` 后无残留订阅或请求。
15. 请求层（`apiCache` / `coinBook`）：同一 key 并发 10 次只发 1 个请求；缓存有效期内的切标签 / 页面往返 0 请求（`EclesiarHelper.cache.stats()` 的 `request` 不涨）；失败后 60 秒内不重试，`NO_TOKEN` / `UNAUTHORIZED` 不冷却，429 冷却 5 分钟；五个「刷新」按钮只重抓自己域内的 key（市场不碰币种挂单、工作不碰地区清单）；刷新失败时旧值仍在且状态栏说清「本次没刷成」；生成 / 保存 / 移除密钥或 401 后不返回旧凭据的数据，国家清单与税率保留；`destroy()` 后 `EclesiarHelper.cache.stats()` 归零、无 pending；`?eh-debug=1` 能对比迁移前后的请求数与 `hit / join / miss / cooldown / refresh`。
16. `workGold`：工作页主显示的工资数字右侧有且只有一个「≈ 金额 + 金图标」只读小字（与货币代码同一行、图标在后），税前那行不标注，币种与工资一致；离开工作页后 `[data-eh-work-gold]` 归零；设置页「使用金价换算」主开关即时生效（市场页与工作页同时开 / 关）；无凭据或没有买单时静默 / 显示「暂无换汇买单」，不重复请求；买单深度不足只在悬浮说明里提示；`destroy()` 后无残留观察器、定时器与订阅。
17. `wageGold`：公司管理页（`/factories` 的「管理」弹层、`/business/{id}` 的「员工」/「招聘信息」区）表头「工资总额每天最多 X CNY」右侧、每个岗位行原始薪资与「实得」之间、招聘「你支付」步进器下方各有一个「≈ 金额 + 金图标」只读小字（不带「/天」），币种与工资一致；行内标注落在原始薪资下方而不是「实得」下方；点工资仍只弹游戏的改薪框（徽标 `pointer-events:none`，不接管点击）；改薪 / 点增减 / 改输入后标注即时更新（值 = 输入框金额 × 买币最优卖单价），不会重复叠加（每处只有一个）；离开页面后 `[data-eh-wage-gold]` 归零；设置页「使用金价换算」主开关即时生效；无凭据或没有卖单时静默 / 显示「暂无换汇卖单」，不重复请求；`destroy()` 后无残留观察器、定时器与订阅。
18. `storageValue` 分类徽标：「食物 / 武器 / 机票 / 原料」四个分组标题的「N 堆 · M」后面各有一个「价值 XXXX + 金图标」（同一行、横线仍撑满右侧），消耗品与其它分类不标；切换分类 / 搜索不改变价值、也不额外发请求。总计区：`.storage-hero` 里容量块下方是四行（总资产 / 仓库商品价值 + 商品市场订单 / 持有货币价值 + 货币挂单价值 / 公司建筑价值），每项都只有一个，重扫不叠加；关闭弹层后 `[data-eh-storage-value]`、`[data-eh-storage-total]` 与 `[data-eh-storage-hint]` 归零。两个分项：关掉「仓库资产统计」→ 分类徽标、总计区与 `data-eh-storage-hint` 灰字一起消失（仓库页整块不挂载）；「计算商品价值」只管仓库页之外的市场页 / 公司管理页标注，不影响仓库页（关掉它，分类徽标与总计里的商品两项照常算）。
19. `storageValue` 的「公司建筑价值」：个人仓库读 `/jobs/companies/fragment/mine`（**用玩家自己的登录凭据**，即使设置了专用密钥也一样；密钥失效时这一项走登录凭据仍能读到，登录凭据失效时才提示）、集团读 `/holding/details/{id}`、国库读 `/country/details/{id}`，值 = Σ 建筑品质价（Q1–Q5 = 10 / 20 / 60 / 170 / 370 金，所有产业同价，不看行情、不产生行情请求）；切仓库实体才重读（60 秒缓存），国库那一份与银行页共用一次请求；还没读到 / 读失败显示「—」并按 0 计入总资产（悬浮说明点名），`companies` 为空数组显示 `0`；品质读不到的公司数值后带 `*` 并在悬浮说明里点名；面板「市场」页有没有行情都不影响这一项；`destroy()` 后无残留订阅与请求。
20. `factoryValue`：公司管理页「最近 7 天 +1,691」右侧、每个员工行产量数字右侧各有一个「价值 XXXX + 金图标」只读小字（不带单位）；「每班次产量」那处原料公司在行下方、成品工厂在「+53 食物」右侧（同一行），不会与 `wageGold` 的徽标互相覆盖或重复叠加；工资 / 最低薪资之类的 `<b>` 不被误标；原料按 `#0`、成品按公司品质 Q 档取价，口径为「产量 × `goodsFeed.bestGold()`」；成品工厂的「消耗 37 谷物」行内末尾有「成本 XXXX + 金图标」，其下另有「净收益 XXXX + 金图标」（负收益红色带 `−`），没有分隔线；进页时按需拉一轮行情（10 分钟 TTL，命中缓存不发请求），行情到货后各处标注同时更新；没有行情时显示灰色「价值 —」/「成本 —」/「净收益 —」；离开页面后 `[data-eh-factory-value]` 与 `[data-eh-factory-hint]` 归零；关掉「计算商品价值」立即整块移除，`destroy()` 后无残留观察器、定时器与订阅。
21. `bankValue`：自己的银行页（`/bank`）用玩家钱包、看别国（`/country/{id}/bank`）用 `GET /country/details/{id}` 的 `wallet`；「货币清单」标题右侧只有一个「总价值 ≈ XXXX + 金图标」（词浅灰、数值金色，标题行的 `text-transform` 与 `letter-spacing` 要显式覆盖），每张货币卡片金额后有「≈ XXXX + 金图标」；口径是「金额 × 卖法币换金的最优买单」，金币卡按面值 1:1 计入且不插徽标；金额为 0 的货币不插徽标、不进总值明细，但按 0 计入总值；缺买单显示灰色 `—`，还没拉到（含失败冷却）这一轮不画；有未折算项时数值带 `*`、悬浮说明逐条点名并列「金额 × 单价 = 金」；离开弹层后 `[data-eh-bank-value]` 与 `[data-eh-bank-total]` 归零；设置页「使用金价换算」主开关即时生效；`destroy()` 后无残留观察器、定时器与订阅。
