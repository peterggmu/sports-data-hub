<div align="center">

<sub>OPEN REFERENCE DATA &nbsp;·&nbsp; 开放参考数据</sub>

<br>

# 🗄️ 数据仓库

<sub>D A T A &nbsp; W A R E H O U S E</sub>

<br>

**把散落的事实，整理成可复用的数据**

<sub>Structured reference data on sport, culture &amp; society · CSV / JSON · CC BY 4.0 + CC0</sub>

<br>

<sub>`peterggmu/sports-data-hub`</sub>

</div>

<br>

<div align="center">

<a href="https://github.com/peterggmu/sports-data-hub/blob/main/docs/data-dictionary.md">📖 数据字典</a> &nbsp;·&nbsp; <a href="https://github.com/peterggmu/sports-data-hub/blob/main/data/registry.json">🗂 中央注册表</a> &nbsp;·&nbsp; <a href="https://github.com/peterggmu/sports-data-hub/blob/main/CONTRIBUTING.md">🤝 贡献指南</a> &nbsp;·&nbsp; <a href="https://github.com/peterggmu/sports-data-hub/blob/main/LICENSE">⚖️ 许可</a>

</div>

<br>

---

<table align="center">
  <tr align="center">
    <td><strong>16</strong><br><sub>数据集 / Datasets</sub></td>
    <td><strong>2,296</strong><br><sub>记录 / Records</sub></td>
    <td><strong>04</strong><br><sub>领域 / Domains</sub></td>
    <td><strong>CC BY 4.0</strong><br><sub>许可 · 1 项 CC0</sub></td>
  </tr>
</table>

> [!NOTE]
> **数字是静态快照。** `16 / 2,296 / 04` 取自 2026.12 的 [`data/registry.json`](data/registry.json)；注册表更新后以文件为准，README 需同步修订。

<br>

---

## 01 &nbsp; 🧭 关于 / About

> 不是一次性的表格收集，也不是抓取脚本的副产品——这里是一套**可追溯、可校验、可复用**的参考数据档案。

以体育数据为主，兼及文化与社会主题：从奥运会主办城市选举、世界杯申办投票，到 UNESCO 创意城市与苏联城市规模，凡散落在各处、值得反复引用的事实，都在这里被整理成带 Schema 的 CSV / JSON。仓库名 `sports-data-hub` 是创建时的历史名称，按既定约定保留不变；实际收录范围不受名字限定。

*A personal reference data archive: sport at its core, extending into culture and society. The name is historical and kept by convention — the scope is general-purpose, not limited to sport.*

| 设计取向 / Principle | 具体做法 / In practice |
| --- | --- |
| **唯一事实来源** / Single source of truth | 标准化记录存于 `data/normalized/`，按 `data/schemas/` 下的 Schema 校验；原始采集结果在 `data/raw/` 只追加、不覆盖 |
| **中央注册表** / One registry | 领域、记录数与各类路径统一登记在 [`data/registry.json`](data/registry.json)；物理目录平铺，逻辑分类可查 |
| **可追溯** / Traceable | 每个数据集具备 `index.csv` 总表、对应 Schema 与稳定 ID；字段与 ID 规则见[数据字典](docs/data-dictionary.md) |
| **开箱可用** / Zero setup | 无需 API、无需账号，直接读文件；默认 CC BY 4.0（署名即可使用），UNESCO 数据集为 CC0 |

<br>

## 02 &nbsp; 📊 数据概览 / At a glance

| 领域 / Domain | 数据集 / Datasets | 记录 / Records | 占比 / Share | 分布 / Distribution |
| --- | ---: | ---: | ---: | --- |
| 🏅 体育 / Sports | 12 | 1,841 | 80.2% | `████████████████░░░░` |
| 🎭 文化 / Culture | 2 | 416 | 18.1% | `████░░░░░░░░░░░░░░` |
| 🔬 科学 / Science | 1 | 29 | 1.3% | `█░░░░░░░░░░░░░░░░░` |
| 👥 社会 / Society | 1 | 10 | 0.4% | `░░░░░░░░░░░░░░░░░░` |
| **合计 / Total** | **16** | **2,296** | **100%** | |

<sub>占比按记录数计算，每格约 5% · 数据快照 2026.12 · 以 data/registry.json 为准 / Share by record count; 2026.12 snapshot.</sub>

<br>

## 03 &nbsp; 🗂 组织方式：物理平铺 + 中央注册表 / Structure

- `data/normalized/` 下所有数据集**平铺存放，不设领域子目录**，保持路径短、结构扁平。
- 每个数据集的逻辑领域（体育 / 文化 / 社会）、记录数与各类路径，统一登记在中央注册表 [`data/registry.json`](data/registry.json)，实现「物理扁平、逻辑可分类」。
- 新增或更新数据集时，必须同步更新 `registry.json`，并使其中记录数与各目录 `index.csv` 保持一致。

<br>

## 04 &nbsp; 📚 数据集清单 / Datasets

| # | 目录 / Dataset | 中文名 / Name | 领域 / Domain | 记录 / Records | 许可 / License |
| ---: | --- | --- | --- | ---: | --- |
| 01 | olympic-host-elections | 奥运会主办城市选举 | 🏅 体育 | 64 | CC BY 4.0 |
| 02 | world-cup-bid-votes | 2026 年世界杯申办投票 | 🏅 体育 | 203 | CC BY 4.0 |
| 03 | womens-world-cup-bid-votes | 2027 年女足世界杯申办投票 | 🏅 体育 | 207 | CC BY 4.0 |
| 04 | womens-world-cup-bid-venues | 2031/2035 女足世界杯申办赛场 | 🏅 体育 | 39 | CC BY 4.0 |
| 05 | u17-world-cup-2026-squads | 2026 卡塔尔 U17 世界杯参赛名单 | 🏅 体育 | 1008 | CC BY 4.0 |
| 06 | unesco-creative-cities | 联合国教科文组织创意城市 | 🎭 文化 | 406 | **CC0 1.0** |
| 07 | soviet-largest-cities | 苏联最大城市 | 👥 社会 | 10 | CC BY 4.0 |
| 08 | dfb-pokal-winners | 德国杯历届冠军 | 🏅 体育 | 83 | CC BY 4.0 |
| 09 | winter-olympics-editions | 冬季奥林匹克运动会历届 | 🏅 体育 | 29 | CC BY 4.0 |
| 10 | efl-cup-finals | 英格兰联赛杯决赛 | 🏅 体育 | 66 | CC BY 4.0 |
| 11 | fifa-club-world-cup-finals | 国际足联俱乐部世界杯决赛 | 🏅 体育 | 21 | CC BY 4.0 |
| 12 | africa-cup-of-nations-finals | 非洲国家杯决赛 | 🏅 体育 | 35 | CC BY 4.0 |
| 13 | yongzhen-reform-exiles | 永贞革新贬谪人物 | 🎭 文化 | 10 | CC BY 4.0 |
| 14 | cfa-cup-champions | 中国足协杯历届冠军 | 🏅 体育 | 36 | CC BY 4.0 |
| 15 | elements-named-after-places | 以地名命名的化学元素 | 🔬 科学 | 29 | CC BY 4.0 |
| 16 | wlf-professional-league-members | 世界足球联赛论坛成员职业联赛组织 | 🏅 体育 | 50 | CC BY 4.0 |
| | **合计 / Total** | **16 个数据集** | | **2,296** | 15 × CC BY · 1 × CC0 |

<sub>目录名即数据集 slug；字段名与 ID 规则见 [`docs/data-dictionary.md`](docs/data-dictionary.md)。逐集许可同时写在 [`data/registry.json`](data/registry.json) 的 `license` 字段 / The directory name is the dataset slug; per-dataset license is also recorded in the registry.</sub>

<br>

## 05 &nbsp; 🧱 分层规则 / Layers

1. **raw**：原样保存采集结果，永不覆盖，便于回溯重跑。
2. **normalized**：按 Schema 清洗后的记录，是唯一事实来源。每个数据集目录遵循统一的「实体目录标准构成」（必备 `index.csv` 总表、一个或多个 JSON 数据文件，并在 `data/schemas/` 有对应 Schema），详见 [`docs/data-dictionary.md`](docs/data-dictionary.md)。
3. **registry**：不存放数据本身，只登记数据集元信息与路径，是浏览和检索全库的入口。

<br>

## 06 &nbsp; 🔄 数据更新流程 / Update Workflow

1. 新数据先入 `data/raw/`；
2. 按 `docs/data-dictionary.md` 清洗，并通过 `data/schemas/` 下对应 Schema 校验；
3. 写入 `data/normalized/` 对应目录，同时更新该目录的 `index.csv`；
4. 在 `data/registry.json` 同步登记或更新该数据集的领域、记录数、路径、许可与更新日期；
5. 提交信息写明数据范围与来源。

<br>

## 07 &nbsp; 🤝 文档与贡献 / Documents & Contributing

- 数据字典与 ID 规则：[`docs/data-dictionary.md`](docs/data-dictionary.md)
- 中央数据集注册表：[`data/registry.json`](data/registry.json)
- 贡献指南：[`CONTRIBUTING.md`](CONTRIBUTING.md)
- 奥运主办城市选举总表：[`data/normalized/olympic-host-elections/index.csv`](data/normalized/olympic-host-elections/index.csv)
- 2026 世界杯申办投票明细：[`data/normalized/world-cup-bid-votes/index.csv`](data/normalized/world-cup-bid-votes/index.csv)
- 2027 女足世界杯申办投票明细：[`data/normalized/womens-world-cup-bid-votes/index.csv`](data/normalized/womens-world-cup-bid-votes/index.csv)
- 2031/2035 女足世界杯申办赛场总表：[`data/normalized/womens-world-cup-bid-venues/index.csv`](data/normalized/womens-world-cup-bid-venues/index.csv)
- 2026 卡塔尔 U17 世界杯球员总表：[`data/normalized/u17-world-cup-2026-squads/index.csv`](data/normalized/u17-world-cup-2026-squads/index.csv)
- UNESCO 创意城市总表：[`data/normalized/unesco-creative-cities/index.csv`](data/normalized/unesco-creative-cities/index.csv)
- 苏联十大城市总表：[`data/normalized/soviet-largest-cities/index.csv`](data/normalized/soviet-largest-cities/index.csv)
- 德国杯历届冠军总表：[`data/normalized/dfb-pokal-winners/index.csv`](data/normalized/dfb-pokal-winners/index.csv)
- 冬季奥运会历届总表：[`data/normalized/winter-olympics-editions/index.csv`](data/normalized/winter-olympics-editions/index.csv)
- 英格兰联赛杯决赛总表：[`data/normalized/efl-cup-finals/index.csv`](data/normalized/efl-cup-finals/index.csv)
- 国际足联俱乐部世界杯决赛总表：[`data/normalized/fifa-club-world-cup-finals/index.csv`](data/normalized/fifa-club-world-cup-finals/index.csv)
- 非洲国家杯决赛总表：[`data/normalized/africa-cup-of-nations-finals/index.csv`](data/normalized/africa-cup-of-nations-finals/index.csv)
- 永贞革新贬谪人物总表：[`data/normalized/yongzhen-reform-exiles/index.csv`](data/normalized/yongzhen-reform-exiles/index.csv)
- 中国足协杯历届冠军总表：[`data/normalized/cfa-cup-champions/index.csv`](data/normalized/cfa-cup-champions/index.csv)
- 以地名命名的化学元素总表：[`data/normalized/elements-named-after-places/index.csv`](data/normalized/elements-named-after-places/index.csv)
- 世界足球联赛论坛成员职业联赛组织总表：[`data/normalized/wlf-professional-league-members/index.csv`](data/normalized/wlf-professional-league-members/index.csv)
- Schema 目录：[`data/schemas/`](data/schemas/)

**参与方式 / Get involved**

| 想做的事 | 入口 |
| --- | --- |
| 报告数据错误 / 建议收录新数据集 | [开一个 Issue](https://github.com/peterggmu/sports-data-hub/issues/new) |
| 直接提交数据更新 | 先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)，再发 PR |

<br>

## 08 &nbsp; ⚖️ 许可与引用 / License & Citation

**按数据集分别授权。** 其余 15 个数据集默认 [CC BY 4.0（署名 4.0 国际）](LICENSE)；`unesco-creative-cities` 采用 [CC0 1.0（公共领域奉献）](https://creativecommons.org/publicdomain/zero/1.0/)。逐集许可见第 04 节清单，并与 [`data/registry.json`](data/registry.json) 的 `license` 字段一致。

| 范围 / Scope | 许可 / License | 复用要求 / Requirements |
| --- | --- | --- |
| 体育、文化、科学与社会的 15 个数据集 | CC BY 4.0 | 注明来源 `peterggmu/sports-data-hub`、附许可证链接、说明是否修改 |
| `unesco-creative-cities` | CC0 1.0 | 无需署名，可自由复制、改编、再发布，无需说明修改 |

**逐集来源 / Per-dataset provenance**

> [!IMPORTANT]
> 本表披露的是**仓库内记录的来源**，不是法律意见。数据来自公开事实与自行整理；凡含第三方表述、清单或个人数据的裁判与再发布，请自行回溯上游条款。

| 数据集 / Dataset | 来源类型 | 需要留意 / Note |
| --- | --- | --- |
| olympic-host-elections | 公开资料整理 | 投票摘要为**表述性文字、按原文逐字保留**；具体上游出处未记录，引用请回溯 |
| world-cup-bid-votes / womens-world-cup-bid-votes | FIFA 官方投票口径 | 仅公开投票事实；非商业参考，不暗示 FIFA 背书 |
| womens-world-cup-bid-venues | 公开资料整理 | **赛场评分未附发布方与口径**，出处待补；若为第三方评分，商用前需授权 |
| u17-world-cup-2026-squads | FIFA 官方名单 | 含球员姓名、出生日期等**个人数据**；仅事实性非商业参考，未用其标志与图片 |
| unesco-creative-cities | UNESCO 公开名单 | 仅事实字段 + 自有中文译名与 Schema，未复制官方描述文本 |
| soviet-largest-cities | 1989 年苏联人口普查 | 普查事实，变化率经重算核对 |
| dfb-pokal-winners | DFB 官方及公开赛果整理 | 仅冠军与赛季等事实字段；1944–1951 因二战停办无冠军，近期赛果据 DFB 官网核对 |
| winter-olympics-editions | 国际奥委会公开资料整理 | 主办地、赛期、参赛规模等事实字段；运动员与 NOC 计数各来源略有出入，统一采用 IOC 口径，1940/1944 因二战取消 |
| efl-cup-finals | EFL 公开赛果整理 | 仅决赛事实字段（球队、比分、球场、上座）；1961–66 两回合制上座留空，重赛/点球等结果据公开资料核对 |
| fifa-club-world-cup-finals | FIFA 公开赛果整理 | 仅决赛事实字段（球队、比分、主办地）；2001–2004、2024 未举办不入表，2025 起为 32 队新赛制 |
| africa-cup-of-nations-finals | CAF 公开赛果整理 | 仅决赛事实字段（球队、比分、主办国）；官方届年与因疫情顺延的实际举办年份有别（2021→2022 初、2023→2024 初），已在备注标注 |
| yongzhen-reform-exiles | 两《唐书》本传及志整理 | 二王八司马贬地/官职据《旧唐书》《新唐书》核对；崖州今地有海口琼山（谭其骧、李勃）与三亚崖城（郭沫若）两说，本表采琼山说并标注 |
| cfa-cup-champions | 中国足协官网及赛报整理 | 仅冠军、比分、场地等事实字段；专业队时代（1956–1992，8 届）与俱乐部时代（1995–2026，28 届）分开统计，2026 决赛据新华社/光明网核对 |
| elements-named-after-places | IUPAC 元素表及公开科普资料整理 | 仅符号、原子序数、地名来源、发现年份等事实字段；发现年份口径见 registry/数据字典（镁 1755 指区分苦土、金属 1808） |
| wlf-professional-league-members | 世界足球联赛论坛（WLF／WLA）公开资料整理 | 仅国家、组织名称等事实字段，成员名单为快照；斯洛伐克/土耳其名称按 WLF 官方拼写订正 |

完整来源与风险标注写在 [`data/registry.json`](data/registry.json) 每个数据集的 `source` 字段。

**为什么 UNESCO 这份是 CC0？** 本表只收录城市、国家、命名年份与创意领域等**事实性信息**——事实本身通常不受著作权保护；中文译名、稳定 ID 与 Schema 是本仓库的整理成果。UNESCO 官方数据集采用 CC BY-SA 4.0，但本仓库未复制其描述性文字或图像，故可对整理后的成果作公共领域奉献。

> [!IMPORTANT]
> CC0 只覆盖本仓库整理后的成果，不代表 UNESCO 官方对其内容改用 CC0。如需引用 UNESCO 的描述性原文，请遵循其官方条款（CC BY-SA 4.0）。

**建议引用格式 / Suggested citation**

> `peterggmu. sports-data-hub [DB/OL]. https://github.com/peterggmu/sports-data-hub, license per dataset (accessed YYYY-MM-DD).`

*Licensed per dataset: CC BY 4.0 by default, CC0 1.0 for `unesco-creative-cities`. Credit `peterggmu/sports-data-hub` where CC BY applies; check the registry for the per-dataset license.*

<br>

---

<div align="center"><sub>peterggmu &nbsp;·&nbsp; 🗄️ 数据仓库 / Data Warehouse &nbsp;·&nbsp; CC BY 4.0 + CC0 &nbsp;·&nbsp; Set in plain Markdown, no external assets.</sub></div>
