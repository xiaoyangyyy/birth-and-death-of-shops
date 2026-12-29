# The Birth and Death of Shops · 全球商铺生死史

从 1900 年到 2026 年，哪些地址出现过商铺？经营者、品牌和业态何时改变？本项目汇集商业名录、登记与许可记录、历史档案、网页和地图数据，分别记录**地址、经营实体、观测和事件**。

**[下载均衡样本 ZIP（201 MB）](https://github.com/xiaoyangyyy/birth-and-death-of-shops/releases/download/v2026.12.26/shops_balanced_sample.zip)** · [分包下载清单](catalog/downloads.csv) · [版本 v2026.12.26](https://github.com/xiaoyangyyy/birth-and-death-of-shops/releases/tag/v2026.12.26) · [字段目录](catalog/columns.csv)

## 数据规模与口径

[合并前后统计](catalog/before_after.csv)按来源汇总。不同来源可能记录同一家店铺，以下数量不能直接当作全球唯一商铺数。

| 记录类型 | 合并后记录数 | 含义 |
| --- | ---: | --- |
| `locations` | 80,568,636 | 商铺所在的地点或地址 |
| `establishments` | 81,984,762 | 在地点经营的实体，同址可能先后有不同店铺 |
| `observations` | 260,881,001 | 某来源在特定时间对商铺的记录 |
| `events` | 57,553,347 | 登记状态、名称、位置等发生变化的记录 |

## 如何判断一家店何时开业或停业

[澳大利亚影院表](data/australian_cinemas/establishments.csv)用 `establishment_id` 标识经营实体，`location_id` 标识地点。研究同址更替时，先按地点整理，再结合名称、来源和日期核对实体身份。

`first_observed` 和 `last_observed` 表示来源可见的观测边界。首次被地图收录可能晚于开业，最后一次被名录收录也不能单独证明停业。若需要登记或许可事件，请先查[事件类型](catalog/event_counts.csv)和[证据分类](catalog/event_evidence.csv)，区分登记日期、许可日期和实际经营日期。

## 选择数据包

1. **按来源下载**。在[来源集合](catalog/collections.csv)查看各集合的观测年份和规模，再到[下载清单](catalog/downloads.csv)按 `collections` 查找压缩包。使用 `download_url` 下载，按 `bytes` 和 `sha256` 校验。历史补录可从[新增档案](catalog/historical_additions.csv)查起。
2. **做跨年比较**。均衡样本 ZIP 中的 [`balanced_observations.csv`](catalog/balanced_download.csv) 以实体与年份的组合为单位，共 1,386,838 行。[`balanced_events.csv`](catalog/balanced_event_download.csv) 以事件为单位，共 776,944 行。
3. **控制年度样本量**。观测表筛选 `equal_annual_sample = 1` 后每年 6,087 行，事件表筛选 `equal_annual_events = 1` 后每年 326 行。每年等量不代表每年跟踪同一批实体。其他加权方案见[分析口径](catalog/analysis_views.csv)和[权重字典](catalog/weight_dictionary.csv)。

均衡样本是合并数据的子集。[data](data/) 下的 CSV 也与部分发布包重叠。请按研究目的选择一份，避免重复计数。来源与原始材料见[来源目录](catalog/sources.csv)。

## 用 Python 核对清单

在仓库根目录运行以下代码即可汇总各包的观测和事件数量，无需下载全部 ZIP。

```python
import csv

with open("catalog/downloads.csv", encoding="utf-8-sig", newline="") as f:
    packages = list(csv.DictReader(f))
for field in ("observations", "events"):
    print(field, sum(int(row[field]) for row in packages))
```
