# 数据字典与 ID 规则

## 实体目录标准构成（normalized 目录规范）

`data/normalized/` 下一个目录即一个数据集，目录名即数据集 slug，所有目录**物理平铺、不设领域子目录**。每个数据集目录必须满足以下标准构成：

1. **`index.csv`（必备）**：该数据集的全量总表，一行一条记录、首行为表头；其数据行数与 `data/registry.json` 中对应数据集的 `record_count` 完全一致。
2. **一个或多个 JSON 数据文件（必备）**：存放结构化记录。
   - 独立实体类：一条记录一个 JSON，文件名与记录 `id` 一致；
   - 事件 / 名册类（如投票、整批城市）：按事件或类别存为一个或多个 JSON 数组文件。
3. **对应 JSON Schema（必备）**：在 `data/schemas/` 下有与该数据集对应的 `.schema.json`，所有 JSON 数据须通过其校验。
4. **中央注册表登记（必备）**：该数据集的 `domain`、`record_count`、`normalized_dir`、`index_path`、`schema_path`、`raw_dir`、`license` 均在 `data/registry.json` 登记；不允许出现未登记的 normalized 数据集目录。`license` 默认 `CC-BY-4.0`；仅 `unesco-creative-cities` 为 `CC0-1.0`（事实性信息 + 本仓库自行整理，未复制上游受版权保护的表述）。
5. **空目录占位**：尚未写入数据的预留目录，用一个空的 `.gitkeep` 文件占位以保留目录；正式入库后移除占位并补齐上述构成。当前 `normalized/` 下无空目录。

raw 层对应约定：每个数据集在 `data/raw/self-collected/<数据集 slug>/` 下保存按日期命名的原始采集文件（如 `2026-11-25.tsv`），只追加、不覆盖，与 normalized 目录一一对应。

## 来源与许可依据（registry `source` 字段）

每个数据集在 `data/registry.json` 除 `license` 外，还需登记 `source` 对象，用于披露引用了谁的数据、承担什么风险：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `type` | string | 来源类型：`third-party-text` 表述性文字 / `official-facts` 官方公开事实 / `unattributed-list` 来源未详清单 / `official-personal-data` 官方个人数据 / `public-facts` 公共事实 |
| `origin` | string | 上游来源描述，尽量具体到版本或年份 |
| `note` | string | 引用与再发布需留意的事项；查不到发布方时写明「未在仓库中记录，待补」，不编造 |
| `risk` | string | 风险标签，供快速判断 |

填写要求：

- **禁止编造来源**：无法确认的上游，如实写「未在仓库中记录」，不填推测的机构或链接。
- **表述性内容单独标明**：如 `vote_summary_zh` 属「原文逐字保留」，须注明为表述而非纯事实。
- **个人数据须标注**：姓名、出生日期等字段注明只作事实性非商业参考，不暗示官方背书。
- **来源不明须警示**：如 `venue_rating` 无发布方与口径，注明出处待补、商用前需授权。

数据集许可遵循此原则：只收录公共事实与自有整理的，可标 `CC0-1.0`（当前仅 UNESCO 创意城市）；含第三方表述、官方口径或第三方清单的，保持 `CC-BY-4.0` 并要求署名。

## 一、ID 规则

- 所有 `id` 使用小写英文 slug，单词间用连字符 `-` 连接，例如 `literature-edinburgh`。
- `id` 一经分配不可更改；实体改名时只修改名称字段。
- 奥运主办城市选举 `id` 格式：`届次年份-summer/winter`，例如 `1936-summer`、`2022-winter`。
- 世界杯申办投票文件 `id` 格式：`YYYY-world-cup-bid`。
- 女足世界杯申办投票文件 `id` 格式：`YYYY-womens-world-cup-bid`。
- 女足世界杯申办赛场 `id` 格式：`申办年份-场馆英文slug`，例如 `2031-mercedes-benz-stadium`、`2035-wembley-stadium`；slug 由场馆英文名转小写、非字母数字统一转连字符。
- U17 世界杯球员 `id` 格式：`u17-年份-国家队代码-两位号码`，例如 `u17-2026-alg-01`；教练 `id` 格式：`u17-年份-国家队代码-coach`，例如 `u17-2026-alg-coach`。
- UNESCO 创意城市 `id` 格式：`类别slug-城市英文slug`；城市 slug 去除重音符、非字母数字统一转连字符，例如 `literature-edinburgh`、`music-ghent`、`crafts-folk-art-santa-fe`。
- 苏联最大城市 `id` 格式：`soviet-largest-cities-当时城市英文slug`，例如 `soviet-largest-cities-moscow`、`soviet-largest-cities-leningrad`。
- 德国杯历届冠军 `id` 格式：`dfb-pokal-winners-赛季slug`，单年赛季 `1935`→`dfb-pokal-winners-1935`，赛季制 `1952/53`→`dfb-pokal-winners-1952-53`（斜杠转连字符）。
- 冬季奥运会历届 `id` 格式：`winter-olympics-年份`，例如 `winter-olympics-1924`、`winter-olympics-2026`；因二战取消的 1940、1944 以原定年份入表，`edition` 为 `null`、`held` 为 `false`。
- 英格兰联赛杯决赛 `id` 格式：`efl-cup-决赛年份`，例如 `efl-cup-1961`、`efl-cup-2026`；赛季比自然年早一年标注（如 `1960/61`）。
- 国际足联俱乐部世界杯决赛 `id` 格式：`fifa-cwc-年份`，例如 `fifa-cwc-2000`、`fifa-cwc-2025`；2001–2004、2024 未举办，不入表。
- 非洲国家杯决赛 `id` 格式：`afcon-官方届年`，例如 `afcon-1957`、`afcon-2025`；因疫情顺延的实际举办年份在 `notes_zh` 标注（如 2021 届于 2022 年初举行）。
- 永贞革新贬谪人物 `id` 格式：`yongzhen-姓名拼音slug`（小写、非字母数字转连字符），例如 `yongzhen-liu-zongyuan`、`yongzhen-wei-zheyi`。
- 中国足协杯历届冠军 `id` 格式：`cfa-cup-年份`，例如 `cfa-cup-1956`、`cfa-cup-2026`。
- 以地名命名的化学元素 `id` 格式：`element-符号小写`，例如 `element-mg`、`element-ts`。
- 世界足球联赛论坛成员 `id` 格式：`wlf-序号两位数字`，例如 `wlf-01`、`wlf-50`（序号随名单快照固定）。
- 日期字段使用 `YYYY-MM-DD`；日期时间使用 ISO 8601 并带时区偏移，例如 `2026-11-25T19:30:00+08:00`。
- 暂缺的字段统一填 `null`，不要留空字符串或自行编造。

## 二、通用字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 全局唯一标识，slug 格式 |
| updated_at | string | 数据最后核对日期，`YYYY-MM-DD` |

## 三、olympic-host-election（奥运主办城市选举）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `届次年份-summer/winter` |
| game_year | integer | 是 | 奥运届次年份 |
| game_type | string | 是 | `summer`（夏季）/ `winter`（冬季） |
| host_city_zh | string | 是 | 最终获选城市/地区，联合主办保留连接号 |
| original_host_zh | string \| null | 否 | 最初获选、后来退出或更换的城市 |
| host_changed | boolean | 是 | 主办地是否发生变更 |
| vote_type | string | 是 | 选举类型，见下方枚举说明 |
| vote_summary_zh | string | 是 | 投票结果原文，逐字保留 |
| confirmation_votes | object \| null | 否 | 确认/提案表决票数：`yes` 赞成、`no` 反对、`abstain` 弃权 |
| candidates | object[] | 是 | 候选城市列表，无票数记录时为空数组 |
| candidates[].city_zh | string | 是 | 候选城市/地区名称 |
| candidates[].round_votes | integer[] | 是 | 各轮得票，按原文顺序；城市被淘汰后不再出现后续轮次，故不强行对齐轮次 |
| candidates[].runoff_votes | integer \| null | 否 | 加赛得票 |
| games_cancelled | boolean | 是 | 该届赛事是否取消 |
| notes_zh | string \| null | 否 | 补充说明 |
| updated_at | string | 是 | 最后核对日期 |

`vote_type` 枚举含义：

- `acclamation`：鼓掌通过 / 一致通过
- `competitive`：有候选城市之间的竞争性投票
- `confirmation`：确认性表决或整体提案（含赞成/反对/弃权）
- `direct`：直接确定，无竞争性投票
- `mail`：邮寄表决
- `no_election`：未举行主办地选举

## 四、world-cup-bid-vote（世界杯申办投票）

整个文件描述一次世界杯主办权投票事件，含元信息、结果统计与全部选票记录。

顶层字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 格式 `YYYY-world-cup-bid` |
| tournament | string | 是 | 对应世界杯名称 |
| vote_date | string | 是 | 投票日期 |
| congress | string | 否 | FIFA 大会届次 |
| location | string | 是 | 投票地点 |
| winning_bid | string | 否 | 胜出申办方 |
| vote_legend | object | 是 | 投票代码含义，含 U/M/N/A 四项 |
| result | object | 是 | 结果统计 |
| records | object[] | 是 | 各足协选票 |
| updated_at | string | 是 | 最后核对日期 |

`result` 字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| eligible_associations | integer | 有投票资格的协会数 |
| valid_votes | integer | 有效票数 |
| united_bid | integer | 联合申办得票 |
| morocco | integer | 摩洛哥得票 |
| none_of_the_bids | integer | 「两个申办都不支持」得票 |
| abstentions | integer | 弃权数（不计入有效票） |
| majority_required | integer | 当选所需票数 |

`records` 字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| confederation | string | 是 | 所属足联：AFC / CAF / CONCACAF / CONMEBOL / OFC / UEFA |
| association_en | string | 是 | 足协英文名称 |
| vote | string | 是 | 选票代码，见下 |

`vote` 代码含义：

- `U`：投联合申办（加拿大 / 墨西哥 / 美国）
- `M`：投摩洛哥
- `N`：选择「两个申办都不支持」（None of the bids），计入有效票
- `A`：弃权（Abstained），不计入有效票

## 五、womens-world-cup-bid-vote（女足世界杯申办投票）

整个文件描述一次女足世界杯主办权投票事件，含元信息、申办方、结果统计、全部选票记录与数据质量说明。

顶层字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 格式 `YYYY-womens-world-cup-bid` |
| tournament | string | 是 | 对应女足世界杯名称 |
| edition | string | 否 | 赛事届次，如 `10th` |
| vote_date | string | 是 | 投票日期 |
| congress | string | 否 | FIFA 大会届次 |
| location | string | 是 | 投票地点 |
| ballot_type | string | 否 | 投票方式，如 `open ballot`（公开投票） |
| winning_bid | string | 否 | 胜出申办方 |
| vote_legend | object | 是 | 投票代码含义，含 BRA/BNG/NAN/ABS 四项 |
| bids | object[] | 否 | 申办方列表，含 `code`、`name_en` |
| result | object | 是 | 结果统计 |
| records | object[] | 是 | 各足协选票 |
| data_quality_notes | string[] | 否 | 数据修正与口径说明，透明记录 |
| updated_at | string | 是 | 最后核对日期 |

`result` 字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| eligible_associations | integer | 有投票资格的协会数 |
| votes_for_bids | integer | 投向申办方的票数（不含 NAN 与弃权） |
| brazil | integer | 巴西得票 |
| bng | integer | 比荷德联合申办得票 |
| none_of_the_bids | integer | 「两个申办都不支持」数 |
| abstentions | integer | 弃权数 |
| majority_required | integer | 当选所需票数 |

`records` 字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| confederation | string | 是 | 所属足联：AFC / CAF / CONCACAF / CONMEBOL / OFC / UEFA |
| association_en | string | 是 | 足协英文名称 |
| vote | string | 是 | 选票代码，见下 |

`vote` 代码含义：

- `BRA`：投巴西（Brazil）
- `BNG`：投比利时 / 荷兰 / 德国联合申办（Belgium-Netherlands-Germany）
- `NAN`：选择「两个申办都不支持」（None of the bids）
- `ABS`：弃权（Abstained）

数据质量约定：当原始数据与 FIFA 官方逐协会记录不一致时，`normalized` 层按官方口径修正，并在 `data_quality_notes` 中逐条说明；`raw` 层始终原样保留，不做改动。

## 六、unesco-creative-city（UNESCO 创意城市）

记录 UNESCO 创意城市网络（Creative Cities Network，2004 年启动）成员的创意领域、城市、国家与命名年份。称号为永久称号。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `类别slug-城市英文slug`，全局唯一 |
| category_en | string | 是 | 创意领域英文名，见下方枚举 |
| category_zh | string | 是 | 创意领域中文名 |
| city_en | string | 是 | 城市英文名 |
| city_zh | string | 是 | 城市中文名 |
| country_en | string | 是 | 国家/地区英文名 |
| country_zh | string | 是 | 国家/地区中文名 |
| year | integer | 是 | 加入/命名年份（按官方批次） |
| notes_zh | string \| null | 否 | 补充说明，如转换领域、年份修正 |
| updated_at | string | 是 | 最后核对日期 |

`category` 枚举（8 个创意领域）：

- `Architecture`：建筑之都（2025 年新设，首批 5 城）
- `Crafts and Folk Art`：手工艺与民间艺术之都
- `Design`：设计之都
- `Film`：电影之都
- `Gastronomy`：美食之都
- `Literature`：文学之都
- `Media Arts`：媒体艺术之都
- `Music`：音乐之都

存储与口径约定：

- `normalized/unesco-creative-cities/` 按类别拆分为 8 个 JSON 文件（`architecture.json`、`crafts-folk-art.json`、`design.json`、`film.json`、`gastronomy.json`、`literature.json`、`media-arts.json`、`music.json`），每个文件为该类别记录数组；`index.csv` 为全部记录总表。
- 共 406 条类别记录、405 个唯一城市；格拉纳达（Granada）是唯一拥有两个领域的城市（文学之都 2014、设计之都 2023），故保留两条记录。
- 里昂（Lyon）2008 年以媒体艺术之都入会，2023 年应其申请转为文学之都，`year` 保留入会年 2008，并在 `notes_zh` 说明。
- 概念区分：UNESCO「世界图书之都」（World Book Capital）为每年一个、为期一年的独立项目，不属于本表，不并入。
- 官方不同来源对总记录数存在 407/408 的口径差异（含历史领域记录与更新时间差）；本表按「当前领域」合并为 405 个唯一城市，不补造未公布城市。

## 七、soviet-largest-city（1989 年苏联十大城市）

记录 1989 年苏联人口普查中人口最多的十个城市，含当时名称、现用名、当时加盟共和国、现属国家与 1979/1989 两次普查人口。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `soviet-largest-cities-` + 当时城市英文 slug |
| rank | integer | 是 | 按 1989 年普查人口排名，1–10 |
| city_zh | string | 是 | 1989 年时城市中文名 |
| city_ru | string | 是 | 1989 年时城市俄文名（西里尔字母） |
| city_en | string | 是 | 1989 年时城市英文名（苏联时期罗马化拼写） |
| current_city_zh | string | 是 | 现用中文名；未改名者与 city_zh 相同 |
| current_city_en | string | 是 | 现用英文名；未改名者与 city_en 相同 |
| republic_zh | string | 是 | 当时所属加盟共和国中文名 |
| country_zh | string | 是 | 现属主权国家中文名 |
| country_en | string | 是 | 现属主权国家英文名 |
| population_1989 | integer | 是 | 1989 年普查人口 |
| population_1979 | integer | 是 | 1979 年普查人口 |
| change_rate | number | 是 | 变化率小数，=(1989-1979)/1979，保留三位小数 |
| change_pct | string | 是 | 变化率百分比字符串，如 12.0% |
| updated_at | string | 是 | 最后核对日期 |

名称与口径约定：

- 解体后三处城市改名：列宁格勒 → 圣彼得堡（1991）、高尔基 → 下诺夫哥罗德（1990）、斯维尔德洛夫斯克 → 叶卡捷琳堡（1991）。
- 基辅、哈尔科夫的英文罗马化由苏联时期的 Kiev、Kharkov 改为乌克兰官方拼写 Kyiv、Kharkiv，中文不变。
- 1989 年为苏联最后一次全联盟普查；十城分属 5 个加盟共和国：俄罗斯 5、乌克兰 2，乌兹别克、白俄罗斯、格鲁吉亚各 1。
- 人口与变化率均按原表口径，未做外部调整；变化率经重算核对无误。

## 八、womens-world-cup-bid-venue（女足世界杯申办赛场）

记录 2031 与 2035 两届女足世界杯申办方案中的候选赛场，含申办年份、主办方、城市、中英文场名、容量与赛场评分。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `申办年份-场馆英文slug`，全局唯一 |
| bid_year | integer | 是 | 申办届次年份，`2031` 或 `2035` |
| host_zh | string | 是 | 主办方：美国 / 墨西哥 / 哥斯达黎加 / 牙买加（2031）；英格兰 / 北爱尔兰 / 苏格兰 / 威尔士（2035） |
| city_zh | string | 是 | 所在城市，`纽约/新泽西` 表示联合举办城市 |
| venue_zh | string | 是 | 赛场中文名，保留原文（含「在建」标注） |
| venue_en | string | 是 | 赛场英文名，与 raw 层一致 |
| capacity | integer | 是 | 容量，单位：人；由 raw 层带千分位的字符串转整数 |
| venue_rating | number | 是 | 赛场评分，取值 0–5，按用户提供清单原样收录 |
| notes_zh | string \| null | 否 | 补充说明，如在建、现用名差异 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- 共 39 条记录：2031 年申办 20 条（美国 14、墨西哥 4、哥斯达黎加 1、牙买加 1），2035 年申办 19 条（英格兰 14、北爱尔兰 1、苏格兰 2、威尔士 2）。
- `normalized/womens-world-cup-bid-venues/` 按申办年份拆分为 2 个 JSON 数组文件（`2031-bid-venues.json`、`2035-bid-venues.json`），`index.csv` 为全部记录总表。
- `bid_year` 由主办方推导：中北美及加勒比主办方归 2031，英国四地区归 2035；raw 层不添加该列，原样保留用户提供的六列。
- 赛场评分按来源清单原样收录，当前未附评分口径或发布方；如后续取得来源，在 `notes_zh` 或本节补充说明。
- 华盛顿 `New RFK Stadium` 原文标注「在建」，墨西哥城条目中文沿用「阿兹特克体育场」、英文为现用名 `Estadio Banorte`，均在 `notes_zh` 说明。

## 九、u17-world-cup-2026-squad（2026 卡塔尔 U17 世界杯参赛名单）

记录 FIFA U-17 World Cup Qatar 2026 的 48 支参赛队、1008 名球员与 48 名主教练，来自官方名单 PDF 版本 1（2026-11-30 16:58 UTC）。

### player（球员）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `u17-年份-国家队代码-两位号码`，全局唯一 |
| tournament | string | 是 | 赛事全名 `FIFA U-17 World Cup Qatar 2026` |
| country | string | 是 | 国家/地区名 |
| code | string | 是 | 三字母国家队代码，如 `ALG` |
| squad_number | integer | 是 | 球衣号码，1–21 |
| position | string | 是 | 位置：`GK` / `DF` / `MF` / `FW` |
| player_name | string | 是 | 名单原文姓名（姓氏大写在前） |
| first_names | string | 是 | 名字 |
| last_names | string | 是 | 姓氏 |
| name_on_shirt | string | 是 | 球衣印名 |
| dob | string | 是 | 出生日期，`YYYY-MM-DD`；由 raw 层 `DD/MM/YYYY` 转换 |
| club | string | 是 | 俱乐部，含国家代码；自由球员为 `N/A (Free Agent)` |
| height_cm | integer | 是 | 身高，单位：厘米 |
| updated_at | string | 是 | 最后核对日期 |

### coach（教练）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `u17-年份-国家队代码-coach` |
| tournament | string | 是 | 赛事全名 |
| country | string | 是 | 执教国家/地区 |
| code | string | 是 | 三字母国家队代码 |
| coach_name | string | 是 | 名单原文姓名 |
| first_names | string | 是 | 名字 |
| last_names | string | 是 | 姓氏 |
| nationality | string | 是 | 国籍，可与执教国家不同 |
| updated_at | string | 是 | 最后核对日期 |

### meta（元信息）

`dataset`、`pdf_version`、`tournament_dates`、`teams_in_document`、`players_extracted`、`coaches_extracted`、`data_gap`、`updated_at`。赛事日期为 2026-11-19 至 2026-12-13；`data_gap` 原文说明：美国队被移除、多米尼加共和国名单已补入，无缺口。

存储与口径约定：

- `normalized/u17-world-cup-2026-squads/` 含 `players.json`（1008 条数组）、`coaches.json`（48 条数组）、`meta.json`（对象）及全量 `index.csv`（以球员为主表，1008 行）。
- `data/schemas/` 下有三个对应 Schema：`u17-world-cup-2026-player.schema.json`、`u17-world-cup-2026-coach.schema.json`、`u17-world-cup-2026-meta.schema.json`；注册表 `schema_path` 指向球员 Schema。
- `data/raw/self-collected/u17-world-cup-2026-squads/` 保存按工作表拆分的原始 TSV：`2026-12-03-players.tsv`、`2026-12-03-coaches.tsv`、`2026-12-03-meta.tsv`，字段与值均原样保留（含 `DD/MM/YYYY` 出生日期与带千分位写法的说明文本）。
- 源工作簿 `FIFA U-17 World Cup Qatar 2026 Squad Data.xlsx` 含 Players / Coaches / Meta 三个工作表；48 队每队恰好 21 人，共 1008 人，数据与 Meta 计数一致。

## 十、dfb-pokal-winner（德国杯历届冠军）

记录德国杯（男足）历届冠军，从 1935 年首届 Tschammer-Pokal 到 2025/26 赛季 DFB-Pokal，共 83 个冠军赛季。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `dfb-pokal-winners-赛季slug`，全局唯一 |
| season | string | 是 | 赛季标签；1935–1943 为单年，1952/53 起为 `YYYY/YY` |
| winner_en | string | 是 | 冠军球队英文名，官方通行拼写 |
| winner_zh | string | 是 | 冠军球队中文译名 |
| city_zh | string | 是 | 冠军球队所在城市中文名 |
| titles | integer | 是 | 该球队截至本赛季的累计夺冠次数 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- 赛事沿革：1935–1943 称 Tschammer-Pokal，二战停办 1944–1951 无冠军，1952/53 起以 DFB-Pokal 复办；1935–1943 用单年标签，1952/53 起用赛季制标签，二者共同构成本表的 `season` 取值格式。
- **去除括号**：原清单中球队名后的夺冠次数括号（如 `纽伦堡 (2)`）、`莱比锡VfB(现莱比锡火车头)` 说明及 `Borussia M.Gladbach[2]` 参考标记均已从名称字段删除；夺冠次数不丢失，改存独立的 `titles` 字段（截至该赛季的累计值，经逐队重算）。
- 名称规范化：`Borussia M.Gladbach` 统一为 `Borussia Mönchengladbach`；三届勒沃库森冠军统一为 `Bayer 04 Leverkusen`；云达不莱梅统一为 `Werder Bremen`。
- 纠错与补全：原清单 `2010/12 多特蒙德` 应为 `2011/12`，已修正；补齐原清单缺失的 `1955/56 卡尔斯鲁厄` 及 `2021/22`–`2025/26` 近期赛果（RB 莱比锡、RB 莱比锡、勒沃库森、斯图加特、拜仁），近期冠军据 DFB 官网核对。
- 冠军统计：共 26 支球队夺冠，拜仁慕尼黑 21 次居首，其后云达不莱梅 6 次，沙尔克04、多特蒙德、法兰克福各 5 次。

## 十一、winter-olympics-edition（冬季奥林匹克运动会历届）

记录历届冬季奥林匹克运动会，从 1924 年夏蒙尼首届到 2026 年米兰-科尔蒂纳第 25 届，含因二战取消的 1940、1944 两届，以及已确定主办地、尚未举办的 2030（法国阿尔卑斯，第 26 届）与 2034（美国盐湖城，第 27 届）两届，共 29 条记录（25 届已举办 + 2 届取消 + 2 届未来）。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `winter-olympics-年份`，全局唯一 |
| edition | integer \| null | 否 | 国际奥委会正式届次（1–25）；取消届次为 `null` |
| year | integer | 是 | 举办年份；取消届次为原定年份 |
| host_country_zh | string | 是 | 主办国中文名 |
| host_city_zh | string | 是 | 主办城市中文名 |
| declarer_zh | string \| null | 否 | 宣布开幕者中文姓名及职务；取消届次为 `null` |
| start_date | string \| null | 否 | 赛期开始 `YYYY-MM-DD`；取消为 `null` |
| end_date | string \| null | 否 | 赛期结束 `YYYY-MM-DD`；取消为 `null` |
| noc_participating | integer \| null | 否 | 参赛国家及地区（NOC）数；取消为 `null` |
| athletes | integer \| null | 否 | 参赛运动员人数；取消为 `null` |
| sports | integer \| null | 否 | 大项（sports）数；取消为 `null` |
| disciplines | integer \| null | 否 | 分项（disciplines）数，对应原表「大项」列 |
| events | integer \| null | 否 | 小项（events）数，对应原表「小项」列 |
| host_country_en | string | 是 | 主办国英文名 |
| host_city_en | string | 是 | 主办城市英文名 |
| held | boolean | 是 | 是否实际举办（对应原表「举办」列） |
| notes_zh | string \| null | 否 | 补充说明、改址/订正等 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **届次与取消**：战时取消的 1940、1944 不计入国际奥委会正式届次（`edition` 为 `null`、`held` 为 `false`）；1948 圣莫里茨为正式第 5 届。1940 主办权经历札幌→圣莫里茨→加尔米施-帕滕基兴的多次改授，最终以原定首站札幌入 `host_city`，并在 `notes_zh` 说明。
- **列名映射**：原表「大项」实为分项数，映射到 `disciplines`；原表「小项」为小项（events）数，映射到 `events`；另按国际奥委会口径补充 `sports`（大项）。`参赛国家及地区`→`noc_participating`，`运动员人数`→`athletes`。
- **纠错与补全**：1948 宣布开幕者由「恩里科·塞里奥」订正为 Enrico Celio（恩里科·塞利奥，瑞士联邦主席）；2002 盐湖城参赛国家及地区数按 IOC 口径由 78 订正为 77；2014 索契运动员数由 2887 订正为 2873；2018 平昌订正为 93 个 NOC、2922 名运动员；2022 北京补全运动员数 2898；2026 米兰-科尔蒂纳补全为 92 个 NOC、2917 名运动员、8 大项/16 分项/116 小项、宣布开幕者意大利总统塞尔焦·马塔雷拉。
- **数据口径提示**：历届参赛规模与项目数存在 IOC 与维基百科、Olympedia 等来源的轻微出入，本表统一采用国际奥委会口径；不同来源的运动员计数可能因「报名数 / 实际入场数」等差异而不同。
- 1924 年夏蒙尼原为「国际冬季运动周」，1926 年被国际奥委会追认为第一届冬奥会；自 1994 年起冬奥会与夏奥会错开两年交替举办。
- **未来届次**：2030（法国阿尔卑斯，第 26 届）与 2034（美国盐湖城，第 27 届）已于 2024-07-24 第 142 次国际奥委会全会确定主办地，但尚未举办，`held` 为 `false`，参赛规模、项目数与赛期字段留 `null`，计划赛期写入 `notes_zh`（未确认前不进结构化的 `start_date`/`end_date`）。

## 十二、efl-cup-final（英格兰联赛杯决赛）

记录英格兰足球联赛杯（EFL Cup，曾冠名 Carabao Cup 等）历届决赛，从 1961 年首届到 2026 年，共 66 届决赛。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `efl-cup-决赛年份`，全局唯一 |
| season | string | 是 | 赛季，如 `1960/61`；比决赛自然年早一年 |
| final_year | integer | 是 | 决赛举行的自然年 |
| winner_en / winner_zh | string | 是 | 冠军球队英文名 / 中文译名 |
| winner_city_zh | string \| null | 否 | 冠军球队所在城市中文名（沿用用户「城市」列） |
| runner_up_en / runner_up_zh | string | 是 | 亚军球队英文名 / 中文译名 |
| score | string | 是 | 决胜场常规比分 |
| aggregate | string \| null | 否 | 两回合制决赛总比分；非两回合为 `null` |
| decided_by | string | 是 | 枚举：`two_legs` / `single` / `extra_time` / `penalties` / `replay` |
| score_detail_zh | string \| null | 否 | 两回合、重赛、点球轮次等补充说明 |
| venue_en | string | 是 | 决赛球场；两回合为两地，1996–2000 温布利改建期间在千禧球场（Cardiff） |
| attendance | integer \| null | 否 | 上座人数；两回合制为 `null` |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **赛制沿革**：1961–1966 决赛为两回合制（主客场各一场，以总比分定冠军），`decided_by=two_legs`、`aggregate` 记总比分、`attendance` 留 `null`；1967 年起改为单场决赛。1997 年前若战平安排重赛（`decided_by=replay`，如 1977 阿斯顿维拉经两次重赛 3–2 加时胜埃弗顿），1997 年后改以加时/点球（`extra_time`/`penalties`）决胜。
- **球场**：1967–2000 及 2008 至今在温布利；2001–2007 因温布利改建在卡迪夫千禧球场（Millennium Stadium）。
- **补全与核对**：用户原表「Season」列全部留空，已按 `决赛年-1/决赛年后两位` 补全；1961–1966 的「Score」留空，已按两回合总比分补齐（如 1961 维拉 3–2 罗瑟汉姆）；补齐 2022–2026 五届（2022 利物浦点球 11–10 切尔西、2023 曼联 2–0 纽卡、2024 利物浦 1–0 切尔西、2025 纽卡 2–1 利物浦、2026 曼城 2–0 阿森纳）及其上座；2021 决赛上座 7,773 为新冠疫情限流所致，非数据缺失。
- **冠军统计**：截至 2026 利物浦 10 次居首，曼城 9 次，曼联 6 次，阿斯顿维拉、切尔西各 5 次。

## 十三、fifa-club-world-cup-final（国际足联俱乐部世界杯决赛）

记录国际足联俱乐部世界杯（FIFA Club World Cup）历届已举办的决赛，从 2000 年首届到 2025 年，共 21 届。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `fifa-cwc-年份`，全局唯一 |
| year | integer | 是 | 赛事年份 |
| host_zh | string | 是 | 主办国中文名 |
| winner_zh / winner_en | string | 是 | 冠军球队中文 / 英文名 |
| runner_up_zh / runner_up_en | string | 是 | 亚军球队中文 / 英文名 |
| score | string | 是 | 决赛比分，含加时/点球自解释标注（如 `0–0（点球 4–3）`、`2–1（加时）`） |
| decided_by | string | 是 | 枚举：`single` / `extra_time` / `penalties` |
| winner_city_zh | string | 是 | 冠军球队所在城市中文名 |
| winner_country_zh | string | 是 | 冠军球队所属国家中文名 |
| notes_zh | string \| null | 否 | 订正记录、赛制/延期说明等 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **未举办年份不入表**：世俱杯 2000 年首届后于 2001–2004 停办（该期间由丰田杯延续洲际对决），2005 年起由 FIFA 每年主办；2024 年为改制停办（当年改办 FIFA 洲际杯，皇家马德里夺冠）。这些年份在正式记录中不存在，仅在 `notes_zh`/本节约定中说明，避免与丰田杯冠军混淆。
- **2025 新赛制**：2025 年起扩军为 32 队、在美国以夏季月度赛制举行（原为每年 12 月 7 队赛制）；该届决赛切尔西 3–0 巴黎圣日耳曼，为世俱杯首个全欧球队会师的决赛。
- **纠错与补全**：用户原表漏 2022、2023、2025 三届已补齐；2021 行数据全缺已补（切尔西 2–1 帕尔梅拉斯·加时，阿联酋主办，因疫情延至 2022 年 2 月）；2009/2011/2015 巴塞罗那的「冠军国家」由误填「意大利」订正为西班牙；2006 冠军城市「阿格雷里港」订正为阿雷格里港（Porto Alegre）；亚军译名规范：马赞比→马泽姆贝（TP Mazembe）、拉查体育俱乐部→卡萨布兰卡拉贾（Raja Casablanca）、利加大学→基多大学（LDU Quito）。
- **比分标注**：加时取胜记 `（加时）`+`extra_time`，点球取胜记 `（点球 X–Y）`+`penalties`（2000 科林蒂安点球 4–3 胜瓦斯科·达伽马）；其余 `single`。
- **冠军统计**：皇家马德里 5 次（2014、2016、2017、2018、2022）居首，巴塞罗那 3 次，科林蒂安、拜仁慕尼黑、切尔西各 2 次。按国家：西班牙 8、英国 5、巴西 4、意大利 2、德国 2。

## 十四、africa-cup-of-nations-final（非洲国家杯决赛）

记录非洲国家杯（Africa Cup of Nations / AFCON）历届决赛，从 1957 年首届到 2025 年，共 35 届。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `afcon-官方届年`，全局唯一 |
| edition | integer | 是 | 非洲杯届次，1–35 |
| year | integer | 是 | 官方届年；因疫情顺延的实际举办年份见 `notes_zh` |
| host_zh / host_en | string | 是 | 主办国中文 / 英文名；联合主办用斜杠分隔 |
| winner_zh / winner_en | string | 是 | 冠军球队中文 / 英文名 |
| runner_up_zh / runner_up_en | string | 是 | 亚军球队中文 / 英文名 |
| score | string | 是 | 决赛比分，含加时/点球/重赛自解释标注 |
| decided_by | string | 是 | 枚举：`single` / `extra_time` / `penalties` / `replay` / `group` |
| notes_zh | string \| null | 否 | 订正与补充说明 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **届年与实际举办年差异**：AFCON 官方以届年命名，但部分届次因故顺延——2013 届为与世界杯错开而单办（打破双数年惯例）；2021 届（喀麦隆）因疫情延至 2022 年 1–2 月举行；2023 届（科特迪瓦）延至 2024 年 1–2 月举行；2025 届（摩洛哥）于 2025 年底至 2026 年初举行。本表以官方届年为主键，差异在 `notes_zh` 标注。
- **联合主办合并**：2000（加纳／尼日利亚）、2012（加蓬／赤道几内亚）为两国联合主办，原表各拆作两行，已合并为单条记录，`host` 用斜杠分隔。
- **早期国号与队名**：1959、1962 冠军/亚军「阿拉伯联合共和国」（UAR，今埃及）保留当时的国号；1968 冠军标注为刚果民主共和国（当时称 Congo-Kinshasa，1971–1997 曾名扎伊尔，1974 冠军即以「扎伊尔」名义），1972 冠军为刚果共和国（布拉柴维尔）。原表「阿拉伯联总共和国」订正为「阿拉伯联合共和国」。
- **特殊决胜方式**：1974 决赛 2–2 战平后重赛 2–0（`decided_by=replay`）；1976 届采用决赛循环赛制，摩洛哥积分夺冠（`decided_by=group`）。其余点球决胜（如 1992 点球 11–10、2012 点球 8–7）与加时取胜均在 `score` 内标注。
- **冠军统计**：埃及 7 次居首（含以阿拉伯联合共和国名义的 1959 届，按本表冠军名分列时埃及 6、UAR 1），喀麦隆 5 次，加纳 4 次，尼日利亚、科特迪瓦各 3 次，阿尔及利亚、刚果民主共和国（含扎伊尔）、摩洛哥各 2 次。

## 十五、yongzhen-reform-exile（永贞革新贬谪人物·二王八司马）

记录唐永贞元年（805）永贞革新失败后被贬的十位核心人物——「二王」（王叔文、王伾）与「八司马」（韦执谊、韩泰、陈谏、柳宗元、刘禹锡、韩晔、凌准、程异），共 10 条记录。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `yongzhen-姓名拼音slug`，全局唯一 |
| person_zh | string | 是 | 人物中文名 |
| person_pinyin | string | 是 | 姓名拼音 |
| group | string | 是 | 枚举：`二王` / `八司马` |
| tang_place | string | 是 | 唐代贬谪地（州名） |
| province_zh | string | 是 | 今省级行政区简称 |
| city_zh | string | 是 | 今对应城市或区县 |
| demoted_title_zh | string | 是 | 贬谪官职 |
| fate_zh | string \| null | 否 | 贬后结局（赐死/卒于贬所/复起等） |
| notes_zh | string \| null | 否 | 原任官、后续迁转等补充 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **史源**：贬地、官职依《旧唐书》《新唐书》本传及《宪宗纪》核对。宪宗即位后先贬远州刺史、再改贬司马；`demoted_title_zh` 记最终定贬之官。王叔文贬渝州司户（非司马），次年（806）被赐死；王伾贬开州司马，不久病卒。
- **八司马定贬诸州**：韦执谊崖州、韩泰虔州、陈谏台州、柳宗元永州、刘禹锡朗州、韩晔饶州、凌准连州、程异郴州，俱称司马。注意各人后续量移（如陈谏后徙封州、柳宗元后徙柳州、刘禹锡后徙连州），本表只记初贬司马之州。
- **崖州今地争议**：唐崖州治舍城，在今海口琼山区一带（谭其骧、李勃考证），本表采此说；郭沫若据《望阙亭》诗主今三亚崖城说，两说并存，已在 `notes_zh` 标注。
- **今地对应**：以唐代州治所在对应到当代地级市/区县（如虔州＝赣州、饶州＝鄱阳、朗州＝常德武陵、渝州＝重庆渝中、开州＝重庆开州），仅取治所方位，不代表辖境。

## 十六、cfa-cup-champion（中国足协杯历届冠军）

记录中国足协杯历届冠军，含其前身「全国足球锦标赛」「全国足球优胜者杯」，从 1956 年首届到 2026 年，共 36 届。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `cfa-cup-年份`，全局唯一 |
| edition | integer | 是 | 届次，1–36 |
| year | integer | 是 | 夺冠年份 |
| tournament_name_zh | string | 是 | 赛事名称（全国足球锦标赛 / 全国足球优胜者杯 / 中国足协杯） |
| era_zh | string | 是 | 枚举：`专业队时代`（1956–1992）/ `俱乐部时代`（1995–2026） |
| champion_at_time_zh | string | 是 | 夺冠当年队名 |
| champion_board_name_zh | string | 是 | 总榜归并队名 |
| runner_up_zh | string | 是 | 亚军当年队名 |
| score | string | 是 | 决赛比分（两回合记总比分，含加时/点球/客场进球标注） |
| decided_by | string | 是 | 枚举：`single` / `extra_time` / `penalties` / `away_goals` / `group` |
| two_legged | boolean | 是 | 决赛是否主客场两回合 |
| venue_zh | string | 是 | 决赛场地；两回合为两地 |
| notes_zh | string \| null | 否 | 卫冕、连冠、更名等说明 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **两个时代分开统计**：1995 年以前为专业队时代（地方/行业代表队，如上海、辽宁、八一），1995 年起为俱乐部时代（职业俱乐部）；两类实体分别计冠，不重复合并。专业队时代 8 届、俱乐部时代 28 届，合计 36 届，与 `cfa-cup-standings.json` 总榜一致。
- **名称沿革**：`champion_at_time_zh` 记夺冠当年队名，`champion_board_name_zh` 记总榜归并名（如 1995 济南泰山→山东泰山、2011 天津泰达→天津津门虎、2018 北京中赫国安→北京国安、2016 广州恒大淘宝→广州恒大）；广州、江苏等已解散俱乐部沿用队史名，不写今名。
- **赛制**：1998–2002、2012–2019 部分年份决赛为主客场两回合（`two_legged=true`）；客场进球制取胜记 `decided_by=away_goals`（如 2002 青岛海牛、2016/2017/2018）。1956 为首届循环赛制无决赛（`decided_by=group`），1990–1992 仅记决赛城市与队名。
- **停办时段**：1957–1959、1961–1983、1987–1989、1993–1994、2007–2010 赛事停办，届次在这些年份不出现（见 `cfa-cup-standings.json` 同级目录口径）。
- **冠军统计（俱乐部时代）**：山东泰山 8 次居首，北京国安 5 次，上海申花 4 次，大连实德、广州恒大、上海海港各 2 次；专业队时代上海、辽宁各 2 次。

## 十七、element-named-after-place（以地名命名的化学元素）

收录元素周期表中以地名（含历史地名、地区、大洲、河流）命名的化学元素，共 29 个，按原子序数升序。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `element-符号小写`，全局唯一 |
| no | integer | 是 | 表内序号，1–29 |
| name_zh | string | 是 | 元素中文名 |
| symbol | string | 是 | 元素符号（IUPAC） |
| atomic_number | integer | 是 | 原子序数 |
| place_origin_zh | string | 是 | 地名来源（中文说明） |
| place_name_original | string | 是 | 来源地名原文/词源 |
| country_region_zh | string \| null | 否 | 对应国家或地区 |
| discovery_year_zh | string | 是 | 发现年份；公元年份或「史前」，区间用全角破折号 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **收录范围**：以地名命名且名称可追溯到具体地点/地区的 29 个元素；以人名（居里、锿等）或天体（铀、镎、钚）命名的不在范围内。
- **发现年份口径**：记「首次识别/发现」年份而非金属单质制得年份——如镁 1755 为约瑟夫·布莱克区分苦土（1808 戴维制得金属）、锶 1790 为斯特朗蒂安铅矿确认（1808 制得金属）；钬取索雷光谱法 1878（1879 克莱夫分离并命名）；铜为「史前」；𬭊 1968—1970 对应杜布纳与伯克利的优先权争议期。
- **伊特比（Ytterby）**：钇、铽、铒、镱 4 种元素直接以该村命名；钪、钬、铥也从该村矿石发现但以其他地名命名。
- **新元素**：𬭊(Db)、𬭶(Hs)、𫟼(Ds)、鿭(Nh)、镆(Mc)、𫟷(Lv)、鿬(Ts) 为 IUPAC 已正式命名元素，中文用字以全国科学技术名词审定委员会公布为准。

## 十八、wlf-professional-league-member（世界足球联赛论坛成员职业联赛组织）

收录世界足球联赛论坛（World Leagues Forum，2017 年成立于苏黎世，现名 World Leagues Association）成员职业联赛组织名单，共 50 个，为名单快照。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | `wlf-序号两位数字`，全局唯一 |
| no | integer | 是 | 表内序号 |
| country_zh | string | 是 | 国家/地区（中文） |
| org_name_en | string | 是 | 组织英文/当地语原名 |
| org_name_zh | string | 是 | 中文译名 |
| note_zh | string \| null | 否 | 名称口径说明 |
| updated_at | string | 是 | 最后核对日期 |

存储与口径约定：

- **成员快照**：WLF 成员随时间增减，本表记录整理时点的成员名单快照；使用时注意时效。
- **名称订正**：斯洛伐克原文「Unia Ligovych Klubov」补正变音符为 **Únia ligových klubov**；土耳其原文「Union of Clubs」按 WLF 官方名单订正为 **Turkish Clubs Union**（Kulüpler Birliği）；德国 WLF 官方作 **DFL Deutsche Fußball Liga**，本表沿用源表「Bundesliga」并在备注注明。
- **同一组织多国同名**（如 Pro League、Premier Soccer League）依国家字段区分，不合并。
