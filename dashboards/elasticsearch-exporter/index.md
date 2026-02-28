# Elasticsearch Exporter Dashboard Index

Individual panels from the Elasticsearch Exporter Grafana dashboard,
split into grafatui-compatible JSON files with at most 4 panels each.

Original source dashboard is preserved in [`attic/`](attic/).

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [cluster-status.json](cluster-status.json) | Elasticsearch: Cluster Status | Cluster health status, total running nodes, active data nodes, and pending tasks. | `$cluster`, `$instance` |
| [shards-active.json](shards-active.json) | Elasticsearch: Active Shards | Active shards, active primary shards, initializing shards, and relocating shards. | `$cluster`, `$instance` |
| [shards-unassigned.json](shards-unassigned.json) | Elasticsearch: Unassigned Shards | Unassigned shards and delayed unassigned shards. | `$cluster`, `$instance` |
| [documents-indexing.json](documents-indexing.json) | Elasticsearch: Indexing & Query | Document count, index size, document indexing rate, and search query rate over time. | `$cluster` |
| [documents-queue.json](documents-queue.json) | Elasticsearch: Thread Queue | Thread pool queue count over time — indicates indexing backpressure. | `$cluster` |
| [system-jvm-stats.json](system-jvm-stats.json) | Elasticsearch: JVM & Disk Stats | Average used JVM heap %, total free JVM memory, total used JVM memory, and free disk space. | `$cluster` |
| [system-thread-pools.json](system-thread-pools.json) | Elasticsearch: Thread Pools & CPU | Thread pool rejections, thread pool sizes, average heap usage (15 min), and average OS CPU utilisation. | `$cluster` |
| [system-gc-network.json](system-gc-network.json) | Elasticsearch: GC & Network | Garbage collection seconds per node and network RX/TX rate (5-min average). | `$cluster` |

## Variables

| Variable | Description | Default |
|---|---|---|
| `$cluster` | Elasticsearch cluster name (regex match) | `elasticsearch` |
| `$instance` | Elasticsearch exporter instance (host:port) | `192.168.99.139:9114` |

