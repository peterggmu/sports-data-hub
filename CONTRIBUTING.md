<div align="center">

# 贡献指南 / Contributing

<sub>把散落的事实整理成可复用的数据 · 一起守住这份数据的一致性</sub>

<br>

<sub>*Turning scattered facts into reusable data — help keep the collection consistent.*</sub>

</div>

<br>

---

## 01 &nbsp; 三种参与方式 / Ways to contribute

| 方式 / Way | 入口 / Entry | 说明 / Notes |
| --- | --- | --- |
| 报告数据错误 / Report an error | [开一个 Issue](https://github.com/peterggmu/sports-data-hub/issues/new) | 提供数据集 slug、记录 `id`、字段、当前值与可核对的来源出处 |
| 建议新数据集 / Propose a dataset | [开一个 Issue](https://github.com/peterggmu/sports-data-hub/issues/new) | 说明领域、数据来源与收录价值 |
| 提交数据更新 / Submit data | 直接发 Pull Request | 先读第 02、03 节与 [数据字典](docs/data-dictionary.md) |

*For corrections and dataset proposals, open an issue. For data updates, send a PR after reading the rules below.*

<br>

## 02 &nbsp; 提交前必读 / Before you start

本仓库的规范以 [README](README.md) 与 [数据字典](docs/data-dictionary.md) 为准，以下是速查清单：

1. **raw 层只追加**：原始采集结果按 `data/raw/self-collected/<数据集 slug>/<日期>` 存放，永不覆盖，便于回溯重跑。
2. **normalized 是唯一事实来源**：按 Schema 清洗后的记录才是正式数据；每个数据集目录必须满足「实体目录标准构成」——必备 `index.csv` 总表、一个或多个 JSON 数据文件，并在 `data/schemas/` 下有对应 Schema。
3. **注册表必须同步**：`data/registry.json` 中登记 `domain`、`record_count`、`normalized_dir`、`index_path`、`schema_path`、`raw_dir`、`license`、`source`；`index.csv` 的数据行数必须与 `record_count` 完全一致。不允许出现未登记的 normalized 数据集目录。
4. **ID 一经分配不可更改**：统一使用小写英文 slug，实体改名时只修改名称字段；各数据集的 ID 格式见数据字典「ID 规则」。
5. **字段规范**：暂缺字段统一填 `null`，不留空字符串、不自行编造；日期用 `YYYY-MM-DD`，日期时间用带时区偏移的 ISO 8601。
6. **提交信息写明数据范围与来源**（README 第 06 节要求）。

<br>

## 03 &nbsp; 数据更新五步 / Update workflow

1. 新数据先入 `data/raw/`；
2. 按 `docs/data-dictionary.md` 清洗，并通过 `data/schemas/` 下对应 Schema 校验；
3. 写入 `data/normalized/` 对应目录，同时更新该目录的 `index.csv`；
4. 在 `data/registry.json` 同步登记或更新该数据集的领域、记录数、路径、许可与更新日期；
5. 提交信息写明数据范围与来源。

<br>

## 04 &nbsp; 许可 / License

按数据集分别授权，逐集标注见 [`data/registry.json`](data/registry.json) 的 `license` 字段与 [README 第 04 节](README.md)：

| 范围 / Scope | 许可 / License | 复用要求 / Requirements |
| --- | --- | --- |
| 其余 6 个数据集 | CC BY 4.0 | 注明来源 `peterggmu/sports-data-hub`、附许可证链接、说明是否修改 |
| `unesco-creative-cities` | CC0 1.0 | 无需署名，可自由复制、改编、再发布 |

新增数据集默认 **CC BY 4.0**。仅在数据只含事实性信息、且未复制上游受版权保护的表述时，才可标 CC0；理由须写入 Issue 或 PR 说明，并同步 README 与注册表。

**来源必须披露**：新增数据集须在 `registry.json` 填 `source`（类型、来源、注意事项、风险）。**查不到的来源就写「未在仓库中记录」，不要编造**；含第三方表述、评分清单或个人数据时，须在 `note` 中标明引用与再发布的限制。字段定义见[数据字典「来源与许可依据」](docs/data-dictionary.md)。

*Licensed per dataset: CC BY 4.0 by default, CC0 1.0 for `unesco-creative-cities`. Add `license` to the registry when introducing a dataset.*

<br>

---

<div align="center"><sub>数据勘误与建议统一走 Issues · 感谢让这份数据更可靠</sub></div>
