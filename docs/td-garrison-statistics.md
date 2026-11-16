# 卫戍协议统计增强技术设计 Web端

| 项目 | 内容 |
| --- | --- |
| 状态 | 待实施，本文件不包含功能代码改动 |
| 日期 | 2026-11-12 |
| 代码基线 | `arknights-stronghold-protocol`，`f460552` |
| 适用入口 | 当前角色、所选赛季的“赛季统计”页及 PNG 导出 |
| 配套设计 | `arknights-plugin/docs/td-garrison-statistics.md` |

## 1 目标与范围

为 Web 端增加常用策略、常用盟约、Boss 击杀和耗时统计，统计在浏览器计算并保存在当前站点的本地存储，继续使用现有森空岛战绩查询。

不建设鹰角通行证登录、官方 SDK 接入或新的绑定方式，不新增服务器统计接口、数据库、定时采集、统计筛选器或近十场叠层报告。现有扫码／Cred 绑定、角色与赛季选择、累计通关、普通击败、奖杯及模式难度表继续使用。新增指标同时出现在统计页和其 PNG 中。

## 2 现有实现与改动原因

| 位置 | 当前职责 | 本次影响 |
| --- | --- | --- |
| [public/skland.js](../public/skland.js) | 浏览器请求 `history-log`，赛季过滤、单批去重和历史资源匹配 | 复用原始字段与匹配版本的资料，不新增接口 |
| [public/garrison-view.js](../public/garrison-view.js) | 战绩归一化、模式难度标签和资源映射 | 增加新指标提取和时间格式化 |
| [public/local-data.js](../public/local-data.js) | localStorage 汇总及 ID 去重 | 引入 v2、旧局补录和新指标汇总 |
| [public/app.js](../public/app.js) | 查询序列、角色赛季状态、统计同步、Web Locks | 将迁移与写入纳入同一个并发边界 |
| [public/views.js](../public/views.js) | `statisticsView`、详情组件 | 统计卡、TOP5、覆盖说明、本局 Boss／耗时 |
| [public/share-image.js](../public/share-image.js) | 从当前 DOM 生成 PNG | 验证新增组件、图片、长内容的导出一致性 |

当前统计键为 `stronghold.statistics.v1:` 加 `JSON.stringify([uid, seasonId])`；值只包含汇总和去重 ID，没有逐局统计事实。`mergeStatistics()` 跳过旧 ID，`syncStatistics()` 只在 ID 数量增长时保存，因此不能补齐旧局的新字段。现有 `storage` 事件也只处理账号键，没有刷新其他标签页写入的统计。

## 3 两端统一统计口径

### 3.1 统计集合与未知值

- 统计当前 UID、所选赛季累计收录的唯一对局，沿用现有模式范围，包括接口返回的教学、单人、协同和极速；本次不新增模式筛选规则。
- 首次使用只能收录森空岛当前仍可返回的对局；窗口外已采集数据继续累计，未采集历史不能补造。
- 各指标分别判断有效性。缺失不等于零，一个指标未知不影响本局的其他指标。
- 转换数值前排除 `null`、空字符串、布尔值及对象，保留真实 `0`、`false` 和合法空集合。
- `completeState` 沿用当前布尔／非零数值成功的语义；非法或缺失结果为未知。

### 3.2 常用策略

以有效 `bandId` 按唯一对局计使用场次，成功、中断、结果未知均可计入使用。

```text
策略使用场次 = 使用该 bandId 的唯一对局数
策略胜率 = 该策略成功局数 / 该策略结果已知局数
```

结果已知数为零显示 `—`。先汇总再用 `Math.round` 得到整数百分比。按使用场次降序、ID 字典序升序展示 TOP5；不足五项不补空卡，缓存保留所有有效策略。展示策略图标、策略名称、场次、胜率，本次不额外建设发起人映射。

### 3.3 常用盟约

来源为 `bondInfo[].bondId / activate / layer`。

- `activate = true` 或有效正数表示已激活，`false`／零表示未激活；缺失、空串及非法值为未知。不能使用 `layer > 0` 代替激活判断。
- 每局按 `bondId` 去重。重复的已激活条目只计一局，最高层数取这些条目中有效非负整数的最大值；未激活条目的层数不参与。
- 集合缺失、不是数组，或包含无法确定 ID／激活状态的条目时，本局盟约指标为未知。`[]` 是有效的无盟约样本。
- 已确认激活但层数无效时仍计使用场次，只把层数视为未知；没有有效层数时显示 `—`。

```text
盟约激活场次 = 激活该盟约的唯一对局数
盟约最高层数 = 这些对局中该盟约有效 layer 的最大值
```

按激活场次降序、ID 字典序升序展示 TOP5，显示图标、名称、激活场次和最高层数。一局可激活多个盟约，盟约场次之和不表示总局数。本次不增加最高层数跳转历史对局的功能。

### 3.4 Boss 击杀

以用户给定的 `acBossInfo`、`isKilled`、`isHidden` 为契约。`readBossEntries` 将数组逐条读取；直接含 `isKilled` 的单对象兼容为一条；其他容器未知，不递归猜测字段路径。联调用脱敏响应确认实际容器结构。

标志仅接受布尔值和 `0/1`（含字符串形式），其余为未知，不使用 `Boolean('0')`。

| 条目条件 | 普通 Boss | 隐秘 Boss |
| --- | --- | --- |
| `isKilled = true` 且 `isHidden = false` | +1 | +0 |
| `isKilled = true` 且 `isHidden = true` | +0 | +1 |
| `isKilled = false` | +0 | +0 |
| 击杀未知，或已击杀但隐秘标志未知 | 本局 Boss 指标未知 | 本局 Boss 指标未知 |

空集合是有效零击杀样本；缺失／`null` 不能转成零。若一条记录影响击杀分类却无法判断，整局 Boss 指标不纳入累计，并减少有效样本数；未击杀条目不要求 `isHidden` 有效。

```text
Boss 总击杀 = 普通 Boss 击杀 + 隐秘 Boss 击杀
```

按 Boss 遭遇条目计数，不按 Boss 类型 ID 跨局去重。中断局已经击杀的 Boss 也计入。不从 `killCnt`、结果状态、回合数或名称推测 Boss；原有普通击败数独立保留。

### 3.5 耗时统计

`gameStartTs`、`gameEndTs` 是秒级 Unix 时间戳，接受整数型数字字符串。要求正的安全整数；明显毫秒值（`>= 10^12`）、缺失及非法值不进入本指标，不自动做毫秒换算。现有日期／奖杯兼容秒毫秒的逻辑可以继续保留。

```text
单局耗时秒数 = gameEndTs - gameStartTs
累计耗时 = 有效单局耗时秒数之和
平均耗时 = 累计耗时 / 有效耗时对局数
最短／最长耗时 = 有效单局耗时的 min／max
```

结束早于开始为无效，相等为有效零秒。中断和结果未知的对局只要时间有效也计入。平均值展示时四舍五入到秒；先累加秒数，再格式化，不能先把每局取整成分钟。统一显示小时、分钟、秒，省略前导零单位；零值为 `0秒`。

### 3.6 样本覆盖

策略、盟约、Boss、耗时分别记录有效对局数，以累计总对局数为分母，例如“耗时数据覆盖 12 / 20 局”。无有效样本显示 `暂无数据`／`—`，有有效样本且合计为零显示 `0`。策略胜率分母是该策略结果已知数，不是累计总对局数。

## 4 v2 快照与纯计算层

新增 `public/statistics-core.js`，独立于 DOM、localStorage、网络和账号凭据，负责迁移、事实合并与汇总。`local-data.js` 保留浏览器存储适配；原始指标提取统一放在 `garrison-view.js`，供统计和详情复用。

```ts
type V1Baseline = {
  recordIds: string[];
  difficulties: Array<{
    modeCode: string; difficultyCode: string; total: number; wins: number;
  }>;
  kills: number;
  killsReported: number;
  latestTrophy: { timeMs: number; value: number } | null;
};

type MetricRecord = {
  id: string;
  versionId: string;
  modeCode: string;
  difficultyCode: string;
  result: boolean | null;
  endTimeMs: number | null; // 沿用最近奖杯的排序规则
  killCnt: number | null;
  trophyAfter: number | null;
  strategyId: string | null;
  bonds: Array<{ id: string; layer: number | null }> | null; // 已激活且单局去重
  bossKills: { normal: number; hidden: number } | null;
  durationSec: number | null;
};

type StatisticsV2 = {
  version: 2;
  legacyV1: V1Baseline | null;
  records: MetricRecord[];
  assets: Array<{
    kind: 'strategy' | 'bond'; id: string; versionId: string;
    name: string; iconUrl: string;
  }>;
};
```

只持久化轻量逐局事实、旧汇总及必要展示资料，不持久化完整阵容、原始响应、短期签名 token 或 Cookie。既有 Cred 存储规则不变；统计快照不复制 Cred。外部 ID 使用 `Map` 索引，保存为稳定排序数组，不直接作为普通对象可写属性。

纯函数建议为 `migrateSnapshot`、`mergeMetricRecords`、`buildStatisticsSummary`，返回 `{ snapshot, summary, changed }`。扩展现有 `summary`，保留旧字段，增加 `strategies`、`bonds`、`boss`、`duration`、`coverage`。

新增 summary 字段约定如下；榜单返回全部排序结果，展示层取前五项。

| 字段 | 结构与语义 |
| --- | --- |
| `strategies` | `[{ id, name, iconUrl, games, wins, resultKnown, winRate }]`；`winRate` 无已知结果时为 `null` |
| `bonds` | `[{ id, name, iconUrl, games, maxLayer }]`；无有效层数时 `maxLayer = null` |
| `boss` | `{ total, normal, hidden, reported }`；`reported = 0` 时三个击杀值为 `null` |
| `duration` | `{ totalSec, avgSec, minSec, maxSec, reported }`；无有效样本时四个时长值为 `null`；`avgSec` 保留精度至展示时舍入 |
| `coverage` | `{ total, strategyReported, bondsReported, bossReported, durationReported }`；`total` 为旧基线与新事实 ID 并集大小 |

与插件端采用相同事实结构、未知值、去重、排序及舍入口径，通过同一脱敏向量验证。两仓库各自运行，不让浏览器导入插件中的 Node.js 文件，不增加共享包部署依赖。

资源必须匹配 `activityId + versionId`。同赛季相同业务 ID 跨版本累计，展示采用最近一局能正确匹配的资料并保存来源版本；找不到资料用 ID 和图标占位。资源查询失败不阻断数值统计，不用当前版本名称猜测旧版本内容。

## 5 本地迁移与补录

### 5.1 新键与旧基线

新键使用 `stronghold.statistics.v2:` 加 `JSON.stringify([uid, seasonId])`；账号键 `stronghold.account.v1` 不变。v1 原键保留，作为迁移来源和回退数据，不原地覆盖。

在锁内优先读取有效 v2；没有 v2 时验证同 UID、赛季的 v1，将其汇总和全部去重 ID 保存为 `legacyV1`，然后合并当前窗口全部有效对局，最后一次 `setItem` 写入完整 v2。无旧数据时从空 v2 开始。

验证 ID 唯一性、非负安全整数计数、`wins <= total`、覆盖数边界及逐局指标范围；旧难度表总数应等于旧 ID 数。旧数据损坏不等于没有旧数据，不允许静默建立并写入空基线 v2 来遮蔽迁移失败。

```text
累计总数 = |legacyV1.recordIds ∪ records.id|
原有基础指标 = legacyV1 原汇总 + records 中不属于 legacy ID 的对局汇总
四类新增指标 = records 中各指标有效事实的汇总
```

旧 ID 再出现时补入新指标，不重复增加旧总局数、通关及击败基线；滑出接口窗口、仅剩旧汇总的记录无法恢复新指标，只保留原累计和明确的覆盖说明。

### 5.2 幂等合并与旧标签页兼容

- 同 ID 缺失／非法值不覆盖已有有效值；有效零、`false`、空集合可覆盖。后续有效修正可增加或减少指标，合并后从事实重算。
- 同批同 ID 按字段取最后一个有效值，盟约先做单局去重；接口窗口中消失的记录不删除。
- 迁移、补录、修正、资料补齐都设置 `changed`；ID 数未增长也可能需要保存。重复的相同输入不触发写入。
- 滚动发布期间旧标签页可能继续写 v1。每次同步若发现 v1 的 ID 集合是当前 `legacyV1` 的严格超集，且全部基线校验通过，则整体吸收该 v1 基线，再按新的 legacy ID 集合排除 v2 中重叠的基础指标。不能把两份汇总直接相加。
- v1 集合缩小、不构成超集或结构损坏时，不替换已有基线；提示刷新旧页面，不反向覆盖 v1，也不丢弃 v2 中已存在的事实。
- 原 v1 基线缺少逐局明细，补录不重写其旧分组汇总；四类新指标按最新有效事实计算。

## 6 并发 错误与账号隔离

所有读取、迁移、合并、写入和清理放在现有 `navigator.locks.request('stronghold.statistics', ...)` 内。继续使用相同锁名，使同步与“解除绑定并清理统计”互斥，不只对最终 `setItem` 加锁。

- 锁内重新读快照，不能使用锁外提前读出的旧对象。合并是同步纯计算，锁内不等待网络／图片／旧资源请求。
- 沿用 `query` 序列检查，并在锁内重新确认当前账号 UID、赛季和序列；解除绑定／切换角色后的旧请求不得回写统计。
- 无 Web Locks 时，读取已有有效缓存并在内存合并本次对局，不写 v2；明确显示“新增统计仅本次有效”。避免承诺不具备保障的跨标签页无损写入，不引入另一套非原子 localStorage 锁。
- 配额不足、禁用存储或 `setItem` 失败时保留原缓存，在内存显示候选统计并返回 `persisted: false`；不静默清理其他账号或历史数据。
- JSON／版本／关键结构校验失败时不覆盖问题键；展示本次可计算数据和保存失败提示。未知版本不按空快照写回。
- 增加当前 UID、赛季的统计键 `storage` 监听：只读并更新当前页，不再次请求接口或回写，防止事件循环；账号键继续沿用现有处理。
- `forgetStatistics(uids)` 清理这批 UID 的 v1、v2 键。保留“同时清除此账号的本地赛季统计”复选框；其他 UID 和无法确认归属的键不删除。

## 7 查询与展示接入

`loadHistory()` 仍只请求一次历史战绩。先从原始记录提取事实；复用 `normalizeHistory()` 的历史版本资源准备能力获取展示资料，资料失败按 ID 降级，再在锁内同步 v2。正常路径不因同一批数据分别供列表和统计而再次请求 `history-log`。版本资源请求沿用现有分批并发上限，不在存储锁内执行。

`renderResults()` 向 `statisticsView` 传扩展 summary、持久化状态及覆盖数。页面顺序为玩家信息 → 原有汇总与 Boss／耗时 → 常用策略 TOP5 → 常用盟约 TOP5 → 现有模式难度表 → 统计来源说明。

- Boss 显示总击杀和普通／隐秘分项；耗时显示累计、平均以及最短／最长。分别附有效样本数。
- 排行卡显示实际数量，保留可读名称和图标回退；手机端换行布局，长名称不裁掉关键数字。
- `detailView`／`recordOverview` 增加本局普通／隐秘 Boss 和耗时；统计与详情共用同一份字段提取结果。
- 无数据时按指标降级，不因 Boss 缺失而隐藏有效策略榜；无效值不渲染成 `NaN`、`Infinity` 或虚假的零。
- 对外文案区分“本地累计对局”和各指标有效样本；不得将部分窗口统计称为完整赛季官方汇总。

## 8 PNG 导出与部署

继续从 `.ledger` 的当前 DOM 导出，不另写 Canvas 统计模板，避免页面与导出计算不同。新增卡片和覆盖说明进入 PNG；交互按钮仍按现有过滤规则排除。图标沿用安全 URL 处理和既有图片嵌入流程，不放宽服务器转发域名规则。

沿用 `downloadShareImage()` 的画布高度、总像素和缩放限制，验收桌面及手机导出的文字清晰度、卡片换行、长内容截断和失效图标回退。超出既有限制时应显示可重试的导出错误，不无限等待。

不新增服务端统计服务、数据库或服务器账号数据。统计均在浏览器计算；现有 OSS 配置和图片转发保持既有职责。部署需同步发布引用 v2 的前端模块，不能混用新 `app.js` 与旧计算模块。

## 9 文件改动清单

| 文件 | 拟改动 |
| --- | --- |
| `public/garrison-view.js` | 指标提取、Boss／时间助手、本局详情字段 |
| `public/statistics-core.js`（新增） | 纯迁移、合并和汇总，和插件共用契约向量 |
| `public/local-data.js` | v1/v2 存储适配、校验、补录、覆盖数及双版本清理 |
| `public/skland.js` | 复用版本资料准备结果，保留现有接口和安全边界 |
| `public/app.js` | 查询序列、全事务锁、内存降级和跨标签页刷新 |
| `public/views.js`、`public/styles.css` | 新统计组件、详情字段、响应式与空值展示 |
| `public/share-image.js` | 必要的导出布局适配；计算逻辑不迁入此处 |
| `test/protocol.test.js`、新统计与存储测试 | 核心规则、迁移、去重、并发、失败场景 |
| `test/fixtures/garrison-statistics-v2.json`（新增） | 与插件一致的脱敏输入及预期 |
| `README.md` | 新指标、本地存储内容、迁移和样本范围说明 |

## 10 验收与验证

| 场景 | 预期 |
| --- | --- |
| 重复 ID、重复刷新和接口窗口滚动 | 不重复计数，不清空窗口外已采集事实 |
| 旧 ID 新增 Boss／时间字段，或有效值修正 | ID 数不变也更新并保存，可减少旧计数和最高层数 |
| 普通／隐秘 Boss、未击杀、中断局击杀 | 严格按 `isKilled / isHidden` 统计，独立于结果 |
| Boss 合法空集合、缺失、非法标志 | 有效零与未知区分，并正确计算覆盖数 |
| 未激活盟约有正层数、同局重复盟约 | 前者排除，后者场次只加一且取已激活有效最大层数 |
| 策略结果未知、无有效层数 | 使用计数保留，胜率／最高层数显示 `—` |
| 秒级起止、倒序、缺失、毫秒值、零秒 | 正确计算、拒绝异常单位、保留真实零秒 |
| v1 有 20 局，本次返回旧 5 局 | 总数 20，新指标最多覆盖 5 局；v1 原键仍在 |
| 旧标签页继续新增 v1 ID | 吸收有效超集基线，与 v2 重叠基础指标不重复累计 |
| 两个标签页同时同步不同对局 | 持锁后重读，最终快照为并集 |
| 同步中切角色、切赛季或清理账号 | 旧请求不写错键，也不在清理后重建旧账号统计 |
| 不支持 Web Locks／存储不可用／配额满 | 内存显示、明确未保存，原数据不被清空 |
| 损坏 JSON 或未知版本 | 不覆盖原键，不输出凭据或原始响应 |
| 其他标签页更新／清空统计 | 当前页刷新对应展示，无回写循环、无跨 UID 数据 |
| 全空、部分未知、有效全零、长名称、图标失效 | 页面语义正确，数值和布局完整 |
| 桌面／手机统计与详情导出 | PNG 与当前组件数字一致，无新增卡片裁切 |

统一数值样例：策略 A 两局（一成功、一中断），策略 B 一局（结果未知）；盟约 X 激活两局，层数 3、7。三局 Boss 分别为普通 1 隐秘 1、普通 1 隐秘 0、合法空集合；前两局耗时 1800、600 秒，第三局未知。预期 A 胜率 50%，B 为 `—`，X 两场／最高 7，Boss 普通 2／隐秘 1／总 3且覆盖 3 局；耗时覆盖 2 局、累计 2400 秒、平均 1200 秒、最短 600 秒、最长 1800 秒。

实施后运行 `npm test`，并完成真实浏览器的本地迁移、双标签页同步、角色赛季切换、存储失败、解除绑定清理及桌面／手机 PNG 验证。纯函数通过不能替代浏览器与导出验收。

## 11 发布与回退

顺序：统一契约和样例 → 字段提取与纯计算 → v2 存储／锁及迁移 → 页面和详情 → PNG 与双标签页验收 → 同步发布前端文件。

回退旧前端时继续读取保留的 v1 键，v2 不删除；重新升级可继续使用 v2。旧前端不保证展示升级后仅保存在 v2 的新增事实，不能宣称回退后仍有完整的新指标。正式上线前先以含 v1 缓存的浏览器验证迁移，不要求用户先清空站点数据。

两端统计规则、未知值或舍入发生变化时，同步修订配套 TD 和契约向量。只改一端的公式不视为完成。
