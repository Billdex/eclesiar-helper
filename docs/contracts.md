# 合同（Contracts）机制探索笔记

> **状态**：非官方探索笔记，不是游戏规则文档，会随版本失效。
> **取样时间**：2026-11-28。
> **来源**：主包 `assets/index-DzCnHan5.js`、合同页分块 `assets/index-D7KseudS.js`（文件名带构建哈希，版本更新后会变）、两次 `/contract/entity/data/get` 的真实响应、官方 wiki 与 Fandom 的零星描述。
>
> **可信度标记**
>
> | 标记 | 含义 |
> | --- | --- |
> | ✅ | 已确认：前端代码或接口响应里直接可见 |
> | ◐ | 推断：由样本拟合或文案推断，未穷举 |
> | ⚠️ | 未确认：没有证据，或不同来源互相冲突 |
>
> 所有「⚠️ 未确认」条目在文末汇总，便于后续逐条验证。

---

## 1. 是什么

✅ 合同是**点对点**的交换契据（游戏内文案叫 *Instrument of Exchange*），不是公开挂单：发起方指定一个对手方，写清「我付出什么」（offer）和「我要对方交付什么」（demand），对方签署后生效。

✅ 入口在 My Places → Contracts，路由 `/contract/{id}`；合同列表页需要登录，游客可以读单份合同但不能创建、不能接受（文案：「Guest accounts can read contracts, but creating one requires a confirmed email.」「Guest accounts cannot accept contracts.」）。

✅ 合同不托管资产。等待审批与签署期间资产留在原主手里：

> "Assets stay with their current owners until every required approval is granted and the recipient signs."

---

## 2. 参与方与资产

✅ 发起身份（`sending_entity`）四选一：

| 类型 | 说明 |
| --- | --- |
| `account` | 玩家账号 |
| `country` | 国家 |
| `holding` | 控股公司 |
| `militaryunit` | 军事单位 |

✅ 合同两侧都可以附加资产，类别固定为七种：

| 类别（接口 `type`） | 界面分类 | 备注 |
| --- | --- | --- |
| `currency` | Currency | 按单位计 |
| `item` | Items | 按件计 |
| `equipment` | Equip. | 一次性，每件单独选 |
| `business` | Companies | 一家一份 |
| `holding` | Shares | 控股股份，按股计 |
| `blog` | Newspapers | 报纸所有权，一份 |
| `gems` | Gems | ✅ 代码里只看到在发起侧追加；⚠️ 是否两侧都能加未确认 |

⚠️ 合同能附加的范围由 `/contract/entity/data/get` 按「发起实体实际持有的资产」下发（样本中 `item: []` 的账号就选不了物品），不是全服物品目录。

---

## 3. 状态与生命周期

✅ 状态文案只有四种：`Pending` / `Accepted` / `Refused` / `Canceled`。

✅ 前端把数值映射成状态（来自合同详情组件）：

```js
status === 1 ? 'accepted'
: status === -1 ? 'refused'
: status === -2 ? 'canceled'
: 'pending'
```

✅ 流程：起草 → `Seal and send`（盖封印发出）→ 对方 `Sign and seal`（签署）→ 若需要审批，先过议会 / 股东 → 生效。对方可拒签（`Refuse signature`），发起方可撤回（`Revoke instrument`）。

✅ 详情接口额外返回 `can_sign`、`can_cancel` 两个布尔，界面据此决定按钮。

⚠️ **是否有自动过期**：前端没有 `expired` 状态文案，状态枚举里也没有第五种。倾向「不自动过期」，但无法证实。议会/股东投票本身有截止时间（24h / 72h），那是审批的期限，不是合同的期限。

---

## 4. 登记费（Registry fee）

这是目前挖得最细的部分，**算法在前端**，改资产时不会发请求。

### 4.1 公式

✅ 合同页分块里的实际代码（改写后）：

```js
function computeCost(from, to, entity, multiplier) {
  const level = Number(entity?.level);
  if (entity?.type === 'account' && level >= 1 && level < 10 && to.length === 0)
    return { rawCost: 0, finalCost: 0 };

  let n = 0.1;
  for (const it of from) n += it.unitCost * Number(it.quantity || 0);
  for (const it of to)   n += it.unitCost * Number(it.quantity || 0);
  return { rawCost: n, finalCost: n * (Number.isFinite(multiplier) ? multiplier : 1) };
}
```

即：

```
finalCost = (0.1 + Σ 付出侧 unitCost × 数量 + Σ 索取侧 unitCost × 数量) × multiplier
```

- ✅ 基础费固定 `0.1` gold，两侧都计费。
- ✅ 低等级免单：发起方是 `account`、等级 1–9、且**索取侧为空**（纯赠送）→ 0。从国家 / 控股 / 军事单位发起不享受。
- ✅ `multiplier` 默认 1，非有限数回退 1，请求失败也回退 1。

### 4.2 单位成本

✅ 各种资产每单位（每件、每股、每单位货币）的成本：

| 类别 | `unitCost` | 说明 |
| --- | --- | --- |
| 货币 | `0.001` | 1000 单位货币 = 1 gold 登记费 |
| 物品 | `contract_cost` | 后端按物品与品质下发，见 4.3 |
| 装备 | `2 × grade` | grade 5 一件就是 10 gold |
| 控股股份 | `0.001` | 按股 |
| 公司 | `1` | 按家，`quantity` 固定 1 |
| 报纸 | `1` | 按份 |
| 宝石 | `0` | 不收费 |

### 4.3 物品的 `contract_cost`

◐ 由两份真实响应拟合：与持有数量无关，是**每股/每件单价**；同品类随品质**线性**增长，每级 +18%（不是复利）：

```
contract_cost = base(Q1) × (1 + 0.18 × (quality − 1))
```

◐ 反推的 Q1 基准价与验证样本（13 个样本全部吻合）：

| 物品 | 反推 base(Q1) | 验证 |
| --- | --- | --- |
| Food | 0.008 | Q2 0.00944、Q3 0.01088、Q4 0.01232 |
| Weapon | 0.0024 | Q4 0.003696、Q5 0.004128 |
| Airplane ticket | 0.012 | Q2 0.01416、Q3 0.01632、Q4 0.01848 |
| Aircraft | 0.00534 | Q3 0.0072624、Q5 0.0091848 |
| Iron（原材料） | — | Q0 直接给 0.002，**不符合上面的公式** |

⚠️ 原材料（Q0）走独立定价，套公式会得到非整数（约 0.00244），所以不能把 0.18 的规则套到 Q0 上。

⚠️ base(Q1) 是固定表、还是跟随市场参考价，目前无法判断；样本只覆盖 5 个品类，未采样钢材、食品 Q5、特殊物品。

### 4.4 倍率 `contract_cost_multiplier`

✅ 来自 `/contract/entity/data/get` 的响应字段，**按发起方实体**下发（切换 `Acting as` 会重新请求，换对手方不会）。

✅ 两份样本都是 `1`，即原价。

✅ 界面在倍率 ≠ 1（差值 > 1e-4）时，登记费下方多一行差额：倍率 < 1 绿色前缀 `-`（打折），> 1 红色前缀 `+`（加价），数值为 `|rawCost − finalCost|`，保留 3 位。

⚠️ **倍率的取值规则未知**。前端只有读取没有计算，主包与更新公告都没有说明；候选因素（实体类型、国家政策、战争状态、等级）全部属于猜测，暂无证据。

### 4.5 显示与结算

✅ 创建页显示 `finalCost.toFixed(3)`；契据详情显示后端落库的 `cost` 字段（`Number(cost).toFixed(3)`），两者同源。

✅ 取消时退费（文案 `"Contract canceled, cost refunded."`）。

⚠️ 被拒（refused）是否退费未确认；创建时是否立即扣款、扣款失败如何处理也未确认。

### 4.6 算例（按样本全选，倍率均为 1）

样本 A（Lv38，无货币/物品/股份）：装备 4 件 grade 1、1、2、2 → `0.1 + (2+2+4+4) + 1（公司）+ 1（报纸） = 14.100` gold。

样本 B（Lv8，含货币、13 种物品、1 装备、5 股、1 公司、1 报纸）：

| 项 | 费用 |
| --- | --- |
| 基础费 | 0.100 |
| 货币 38.517 单位 × 0.001 | 0.0385 |
| 物品（数量 × 单价） | 1.3018 |
| 装备 1 件 grade 1 | 2.000 |
| 股份 5 × 0.001 | 0.005 |
| 公司 / 报纸 | 2.000 |
| 合计 | **5.4453 gold** |

样本 B 的账号 Lv8，若只放 offer、不加 demand，按 4.1 的免单规则登记费为 0。

---

## 5. 强制审批

✅ 两类审批独立开关，由 `/contract/entity/data/get` 返回 `congressional_approvals_enabled` / `shareholder_approvals_enabled`（可为 `false`，则审批数组一律视为空）。

### 5.1 议会批准

✅ 触发条件：合同涉及国家或国有机构（文案："Every contract involving a country or a state-controlled institution requires Congress approval."）。

✅ 门槛：

| 情形 | 通过票 | 时限 |
| --- | --- | --- |
| 公司或控股股份转让（任一方向） | ≥ 2/3 全部合格票 | 72 小时 |
| 其他合同 | > 1/2 全部合格票 | 24 小时 |

✅ 投票开始后合同条款冻结，静默不算通过；合同在所有必需审批通过且对方签署前保持 pending。

### 5.2 股东批准

✅ 触发条件：控股赠与、公司或报纸转让、以及受益于管理层或其所控实体的关联交易。

✅ 门槛：> 50% 全部合格股份；涉及受益股东时，改为「非受益股东所持股份」中 > 50%。

✅ 状态枚举：`required` / `pending` / `approved` / `rejected` / `expired` / `stale`；`stale` 表示需要重新发起批准。

⚠️ 审批与签署的先后顺序、`POST /contract/{id}/approval` 的具体语义（发起请求 / 代投 / 刷新）未确认。

---

## 6. 接口清单

✅ 全部需要账号凭据；无 token 时业务接口一律 401，公开 API 文档（`/zh-CN/api`）里没有 contract 分区。

| 方法 | 路径 | 参数 / 说明 |
| --- | --- | --- |
| POST | `/contract/create` | 表单：`target_id`、`target_type`、`sending_entity`、`from_id`、`from_attachments[i][type/id/quantity]`、`to_attachments[i][...]`；数量的小数点被转成 `.` |
| POST | `/contract/sign` | `contractid`、`answer`；⚠️ `answer` 取值未确认 |
| POST | `/contract/{id}/approval` | 空表单；⚠️ 语义未确认 |
| GET | `/contract/list/{t}/{r}?tab&page` | `tab` ∈ `pending` / `sent` / `all`；⚠️ `{t}/{r}` 含义未确认 |
| GET | `/contract/get/{id}` | 详情 |
| GET | `/contract/catalog` | ⚠️ 具体内容未确认（需登录） |
| GET | `/contract/actors` | 可选对手方（玩家 / 国家 / 控股 / 军事单位） |
| POST | `/contract/entity/data/get` | 表单：`id`、`type`、`from_type`、`from_id`；返回发起实体可附加资产与倍率 |

响应统一信封 `{ code, description, data }`。

---

## 7. `/contract/entity/data/get` 返回结构

✅ 主要字段：

```
data
├── entity { type, id, name, avatar, level }
├── currency[] { id, name, avatar, balance }
├── item[] { id, name, avatar, quality, quantity, amount, permanent_amount,
│            contract_cost, expires_at, expiring_amount, expiries[] }
├── equipment[] { id, name, category, slot, equipped, locked, trade_locked_until,
│                 avatar, grade, ...各项加成 }
├── holding[] { id, name, avatar, shares }
├── business[] { id, name, avatar, quality, type_name, region_name, ruler_country_name }
├── blog[] { id, name, avatar }
├── contract_cost_multiplier
├── congressional_approvals_enabled
├── shareholder_approvals_enabled
├── congressional_countries[]
├── congressional_approvals[] / shareholder_approvals[]
└── pending_congressional_approval / pending_shareholder_approval
```

◐ `expires_at` / `expiries` 用于临时物品（默认 `null` 表示永久），与合同费用无关。

---

## 8. 与其他系统的交互

- ✅ 装备经合同易手会变成「100% 玩家来源」，不再产生 Scavenger Gold；合并装备时按五个输入的平均比例继承。
- ✅ 官方 wiki `Companies`：通过合同接收公司**不新增** 7 天交易锁（市场买入才加），但搬厂仍需等 30 天。
- ✅ 官方 wiki `Rules`：单笔 > 200 gold、同一实体单日 > 1000 gold 会触发 RMT 审查；线下交易永久封号。大额合同属于该审查范围（⚠️ 合同是否单独计数未确认）。
- ◐ Fandom `Level Restrictons`（2025-03 最后更新）：<7 级不能创建金额超过 1 gold 的合同、每天最多 3 份。**这条可能已过时**，当前前端只看到 4.1 的 Lv1–9 免单规则，没有看到该限额的实现或文案。
- ⚠️ 特殊物品：前端文案是「未验证手机号时，通过拍卖或合同交易特殊物品受限」，与 Fandom 的「特殊物品不能走合同」冲突，以现版本为准但未实测。

---

## 9. wiki 里的描述与适用场景

**结论：两套 wiki 都没有「什么时候该用合同」的指南**，`contract` 只在少数页面作为一句规则或背景出现。

### 9.1 覆盖情况

✅ 官方 wiki（`wiki.eclesiar.com`）全站 50 页的 wikitext 一次性扫描，`contract` 只出现在 2 页。

`Companies`：

> "A 7-day trade lock blocks resale and contract transfer."
> "Receive a company through a contract — the transfer adds no new 7-day trade lock."
> "A market purchase or contract transfer changes the company's owner, while keeping its location and employees."

`General Market`：

> "However, you can't buy the product which means that you'll have to travel to this country or sign a contract with one of its sellers."

✅ Fandom（`eclesiar.fandom.com`）全文索引命中 2 页：

- `Level Restrictons`：<7 级的金额上限与每日份数、特殊物品限制（见第 8 节，可能过时）。
- `France`：一句历史叙事，不是机制说明。

> ⚠️ 官方 wiki 的站内搜索索引不可用——`list=search` 对明显含 `contract` 的页面也返回 0 命中，所以上面的结论来自逐页全文扫描，不是搜索框。

### 9.2 唯一明确的适用场景

✅ 只有 `General Market` 那句：**目标国买不到或买不到你的货时，要么亲自过去，要么与该国卖家签合同**。

◐ `Companies` 的表格给出一个隐含优势：**公司走合同过户不新增 7 天交易锁**（市场买入才加），位置与员工不变。wiki 没有把它总结成「推荐用合同」。

### 9.3 wiki 没写、但游戏支持的用途

以下来自前端文案与更新公告，不是 wiki：

| 场景 | 来源 |
| --- | --- |
| 报纸 / 报纸所有权转让 | 更新日志 Patch 1.4（2025-08） |
| 控股股份转让（需股东批准） | 前端审批文案（5.2） |
| 国家、国有机构之间的合同（需议会批准） | 前端审批文案（5.1） |
| 玩家间赠送，含控股赠与（需股东批准） | 前端审批文案（5.2） |
| 装备转移（会成为 100% 玩家来源，不再产生 Scavenger Gold） | 更新公告 19–27 Oct 2026 |

⚠️ 这些用途「能做什么、要不要审批」在前端都有明确分支；但「什么情况下划算」属于玩家策略，wiki 与游戏文案都没有给出。

---

## 10. 未确认清单（按优先级）

1. ⚠️ `contract_cost_multiplier` 由什么决定（实体类型？政策？战争？）——需要对比国家 / 控股 / 军事单位发起的响应。
2. ⚠️ `contract_cost` 的 Q1 基准价是固定表还是跟随行情；原材料 Q0 的独立定价规则。
3. ⚠️ 合同是否有自动过期；详情接口是否会出现第五种状态。
4. ⚠️ 单份合同的资产条目上限、每日创建上限（Fandom 的 3 份/天是否仍生效）。
5. ⚠️ `POST /contract/sign` 的 `answer` 取值、`/contract/{id}/approval` 的语义。
6. ⚠️ `/contract/list/{t}/{r}` 的两个路径参数含义。
7. ⚠️ 创建时是否立即扣费、被拒（refused）是否退费。
8. ⚠️ 宝石是否两侧都能附加；`unitCost = 0` 是否意味着宝石过合同完全免费。
9. ⚠️ 装备 `grade` 的取值范围（成本为 `2 × grade`，样本只到 grade 2）。
10. ⚠️ 特殊物品在新版本中的实际限制。

---

## 11. 复现方法

1. 登录游戏，进入合同创建页（My Places → Contracts → Create）。
2. Network 面板过滤 `contract/entity/data/get`，该请求在选择发起实体时发出，响应即本文件第 7 节结构。
3. 改资产不会发请求；登记费变化全部来自 4.1 的本地公式，可用响应里的 `contract_cost` 与 `contract_cost_multiplier` 手算核对。
4. 切换 `Acting as` 可拿到不同实体的倍率与资产清单（第 10 节第 1 条）。
5. 不要在正式环境用大额合同做实验：创建会真实计费，取消才退款（退还逻辑见 4.5）。
