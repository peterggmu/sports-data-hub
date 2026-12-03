<div align="center">

<sub>OPEN REFERENCE ARCHIVE &nbsp;·&nbsp; 开放参考数据档案</sub>

<br>

# 📐 事实的秩序

<sub>O R D E R &nbsp; O F &nbsp; F A C T S</sub>

<br>

**把散落的事实，整理成可复用的数据**

<sub>Structured reference data on sport, culture &amp; society · CSV / JSON · CC BY 4.0</sub>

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
    <td><strong>07</strong><br><sub>数据集 / Datasets</sub></td>
    <td><strong>1,937</strong><br><sub>记录 / Records</sub></td>
    <td><strong>03</strong><br><sub>领域 / Domains</sub></td>
    <td><strong>CC BY 4.0</strong><br><sub>许可 / License</sub></td>
  </tr>
</table>

> [!NOTE]
> **数字是静态快照。** `07 / 1,937 / 03` 取自 2026.12 的 [`data/registry.json`](data/registry.json)；注册表更新后以文件为准，README 需同步修订。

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
| **开箱可用** / Zero setup | 无需 API、无需账号，直接读文件；CC BY 4.0，署名即可使用 |

<br>

## 02 &nbsp; 📊 数据概览 / At a glance

| 领域 / Domain | 数据集 / Datasets | 记录 / Records | 占比 / Share | 分布 / Distribution |
| --- | ---: | ---: | ---: | --- |
| 🏅 体育 / Sports | 5 | 1,521 | 78.5% | `████████████████░░░░` |
| 🎭 文化 / Culture | 1 | 406 | 21.0% | `████░░░░░░░░░░░░░░` |
| 👥 社会 / Society | 1 | 10 | 0.5% | `░░░░░░░░░░░░░░░░░░` |
| **合计 / Total** | **7** | **1,937** | **100%** | |

<sub>占比按记录数计算，每格约 5% · 数据快照 2026.12 · 以 data/registry.json 为准 / Share by record count; 2026.12 snapshot.</sub>

<br>

## 03 &nbsp; 🗂 组织方式：物理平铺 + 中央注册表 / Structure

- `data/normalized/` 下所有数据集**平铺存放，不设领域子目录**，保持路径短、结构扁平。
- 每个数据集的逻辑领域（体育 / 文化 / 社会）、记录数与各类路径，统一登记在中央注册表 [`data/registry.json`](data/registry.json)，实现「物理扁平、逻辑可分类」。
- 新增或更新数据集时，必须同步更新 `registry.json`，并使其中记录数与各目录 `index.csv` 保持一致。

<br>

## 04 &nbsp; 📚 数据集清单 / Datasets

| # | 目录 / Dataset | 中文名 / Name | 领域 / Domain | 记录数 / Records |
| ---: | --- | --- | --- | ---: |
| 01 | olympic-host-elections | 奥运会主办城市选举 | 🏅 体育 | 64 |
| 02 | world-cup-bid-votes | 2026 年世界杯申办投票 | 🏅 体育 | 203 |
| 03 | womens-world-cup-bid-votes | 2027 年女足世界杯申办投票 | 🏅 体育 | 207 |
| 04 | womens-world-cup-bid-venues | 2031/2035 女足世界杯申办赛场 | 🏅 体育 | 39 |
| 05 | u17-world-cup-2026-squads | 2026 卡塔尔 U17 世界杯参赛名单 | 🏅 体育 | 1008 |
| 06 | unesco-creative-cities | 联合国教科文组织创意城市 | 🎭 文化 | 406 |
| 07 | soviet-largest-cities | 苏联最大城市 | 👥 社会 | 10 |
| | **合计 / Total** | **7 个数据集** | | **1,937** |

<sub>目录名即数据集 slug；字段名与 ID 规则见 [`docs/data-dictionary.md`](docs/data-dictionary.md)。/ The directory name is the dataset slug.</sub>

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
4. 在 `data/registry.json` 同步登记或更新该数据集的领域、记录数、路径与更新日期；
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
- Schema 目录：[`data/schemas/`](data/schemas/)

**参与方式 / Get involved**

| 想做的事 | 入口 |
| --- | --- |
| 报告数据错误 / 建议收录新数据集 | [开一个 Issue](https://github.com/peterggmu/sports-data-hub/issues/new) |
| 直接提交数据更新 | 先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)，再发 PR |

<br>

## 08 &nbsp; ⚖️ 许可与引用 / License & Citation

本仓库数据采用 [CC BY 4.0（署名 4.0 国际）](LICENSE) 许可。转载、改编或再发布时，请注明来源为 `peterggmu/sports-data-hub`、提供许可证链接，并说明是否作了修改。

*Licensed under CC BY 4.0. Please credit `peterggmu/sports-data-hub`, link the license, and indicate whether changes were made.*

> **建议引用格式 / Suggested citation**
>
> `peterggmu. sports-data-hub [DB/OL]. https://github.com/peterggmu/sports-data-hub, CC BY 4.0 (accessed YYYY-MM-DD).`

<br>

---

<div align="center"><sub>peterggmu &nbsp;·&nbsp; 📐 事实的秩序 / Order of Facts &nbsp;·&nbsp; CC BY 4.0 &nbsp;·&nbsp; Set in plain Markdown, no external assets.</sub></div>
