主要记录clickhouse核心的内容，涉及mergetree、数据查询和分布表等

### mergeTree

MergeTree系列引擎支持数据复制（使用[Replicated*](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/replication#table_engines-replication) 的引擎版本），分区和一些其他引擎不支持的其他功能。

该类型的引擎：

[MergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/mergetree#mergetree)
[ReplacingMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/replacingmergetree#replacingmergetree)
[SummingMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/summingmergetree#summingmergetree)
[AggregatingMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/aggregatingmergetree#aggregatingmergetree)
[CollapsingMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/collapsingmergetree#table_engine-collapsingmergetree)
[VersionedCollapsingMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/versionedcollapsingmergetree#versionedcollapsingmergetree)
[GraphiteMergeTree](https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/graphitemergetree#graphitemergetree)
