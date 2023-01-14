主要记录clickhouse核心的内容，涉及mergetree、数据查询和分布表等

### mergeTree

MergeTree系列引擎支持数据复制（使用[Replicated*](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/replication#table_engines-replication) 的引擎版本），分区和一些其他引擎不支持的其他功能。

该类型的引擎：
* MergeTree
* ReplacingMergeTree
* SummingMergeTree
* AggregatingMergeTree
* CollapsingMergeTree
* VersionedCollapsingMergeTree
* GraphiteMergeTree


