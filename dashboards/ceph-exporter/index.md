# Ceph Exporter Dashboard Index

Individual panels from the [Ceph Exporter](https://github.com/ceph/ceph) Grafana dashboards,
split into grafatui-compatible JSON files with at most 4 panels each.

Original source dashboards are preserved in [`attic/`](attic/).

> **Variables**: Set `$cluster` and `$job` to match your Prometheus scrape configuration.
> Most dashboards also require a selector variable (e.g. `$osd`, `$pool_name`) specific to the panel group.

## MultiCluster (ceph-mutlicluster.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [mc-cluster-state-stats.json](mc-cluster-state-stats.json) | MultiCluster: Cluster State Stats | Cluster status, monitors in quorum, pool count, and total cluster capacity. | `$job` |
| [mc-cluster-state-capacity.json](mc-cluster-state-capacity.json) | MultiCluster: Cluster Capacity | Used capacity stat and used capacity gauge for the Ceph cluster. | `$job` |
| [mc-osd-state-counts.json](mc-osd-state-counts.json) | MultiCluster: OSD State Counts | OSD counts: in-service, out-of-service, up, and down. | `$job` |
| [mc-osd-state-latency.json](mc-osd-state-latency.json) | MultiCluster: OSD State Latency Stats | Average PGs per OSD, OSD apply latency, commit latency, and monitor latency. | `$job` |
| [mc-cluster-perf.json](mc-cluster-perf.json) | MultiCluster: Cluster Performance | Cluster capacity, IOPS, throughput, and hourly object increase over time. | `$job` |
| [mc-cluster-growth.json](mc-cluster-growth.json) | MultiCluster: Capacity Growth | Hourly cluster capacity increase — useful for capacity planning. | `$job` |
| [mc-rgw-state.json](mc-rgw-state.json) | MultiCluster: RGW State | RadosGW request rate, cache usage, QPS, and throughput. | `$job` |
| [mc-rocksdb-state.json](mc-rocksdb-state.json) | MultiCluster: RocksDB State | BlueFS log size, RocksDB GET rate, BlueFS DB utilisation, and BlueFS slow DB utilisation. | `$job` |
| [mc-osd-latency.json](mc-osd-latency.json) | MultiCluster: OSD Latency | OSD total latency, apply latency, and commit latency over time. | `$job` |
| [mc-objects-health.json](mc-objects-health.json) | MultiCluster: Objects & PG Health | Objects in cluster, unfound/degraded/misplaced objects, all PG states, and faulty PGs. | `$job` |
| [mc-recovery.json](mc-recovery.json) | MultiCluster: Recovery Operations | Ceph cluster recovery operation rate over time. | `$job` |
| [mc-osd-utilization.json](mc-osd-utilization.json) | MultiCluster: OSD Utilization | OSD storage used (bytes) and OSD used percentage per OSD. | `$job` |

## CephFS (cephfs-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [cephfs-mds-performance.json](cephfs-mds-performance.json) | CephFS: MDS Performance | MDS workload (client I/O ops) and client request load for the selected MDS server. | `$cluster`, `$job`, `$mds_servers` |

## Host Details (host-details.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [host-system-overview.json](host-system-overview.json) | Host: System Overview | OSD count, CPU utilisation, RAM usage, and network load for the selected Ceph host. | `$cluster`, `$job`, `$ceph_hosts` |
| [host-system-network.json](host-system-network.json) | Host: Network & Capacity | Network drop rate, raw OSD capacity, and network error rate for the selected host. | `$cluster`, `$job`, `$ceph_hosts` |
| [host-disk-performance.json](host-disk-performance.json) | Host: OSD Disk Performance | Disk IOPS, throughput, latency, and utilisation for OSD devices on the selected host. | `$cluster`, `$job`, `$ceph_hosts` |

## Hosts Overview (hosts-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [hosts-overview-stats.json](hosts-overview-stats.json) | Hosts Overview: Summary Stats | OSD host count, average CPU busy %, average RAM utilisation, and physical IOPS across all OSD hosts. | `$cluster`, `$job`, `$osd_hosts` |
| [hosts-overview-graphs.json](hosts-overview-graphs.json) | Hosts Overview: Top Host Graphs | Average disk utilisation, network load, and graphs of the top 10 hosts by CPU and network load. | `$cluster`, `$job`, `$osd_hosts` |

## OSD Device Details (osd-device-details.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [osd-device-performance.json](osd-device-performance.json) | OSD Device: Logical Performance | OSD latency, read/write IOPS, and read/write bytes for the selected OSD. | `$cluster`, `$job`, `$osd` |
| [osd-physical-device.json](osd-physical-device.json) | OSD Device: Physical Disk Performance | Physical device latency, R/W IOPS, R/W throughput, and disk utilisation % for the OSD's backing device. | `$cluster`, `$job`, `$osd` |

## OSDs Overview (osds-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [osds-latency.json](osds-latency.json) | OSDs Overview: Latency | OSD read latencies, highest-read-latency table, OSD write latencies, and highest-write-latency table. | `$cluster`, `$job` |
| [osds-summary.json](osds-summary.json) | OSDs Overview: Type & PG Distribution | OSD type summary, objectstore types, OSD size distribution pie charts, and PG count per OSD. | `$cluster`, `$job` |
| [osds-rw-profile.json](osds-rw-profile.json) | OSDs Overview: Hits Ratio & R/W Profile | OSD onode cache hit ratio and overall cluster read/write operation profile. | `$cluster`, `$job` |

## Pool Detail (pool-detail.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [pool-detail-overview.json](pool-detail-overview.json) | Pool Detail: Capacity & IOPS | Pool capacity used %, time-till-full estimate, object ingress/egress, and client IOPS for the selected pool. | `$cluster`, `$job`, `$pool_name` |
| [pool-detail-throughput.json](pool-detail-throughput.json) | Pool Detail: Throughput & Objects | Client throughput and object count over time for the selected Ceph pool. | `$cluster`, `$job`, `$pool_name` |

## Pool Overview (pool-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [pool-overview-stats-1.json](pool-overview-stats-1.json) | Pool Overview: Counts & Capacity | Total pool count, pools with compression, total raw capacity, and raw capacity consumed. | `$cluster`, `$job` |
| [pool-overview-stats-2.json](pool-overview-stats-2.json) | Pool Overview: Compression Stats | Logical data stored, compression savings, compression eligibility %, and compression factor. | `$cluster`, `$job` |
| [pool-overview-perf.json](pool-overview-perf.json) | Pool Overview: Performance | Pool overview table, top-N client IOPS by pool, top-N bandwidth by pool, and raw capacity usage. | `$cluster`, `$job`, `$topk` |

## RGW Instance Detail (radosgw-detail.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [rgw-detail-instance.json](rgw-detail-instance.json) | RGW: Instance Detail | GET/PUT latencies, bandwidth by HTTP operation, HTTP request breakdown, and workload type breakdown for the selected RGW instance. | `$cluster`, `$job`, `$rgw_servers` |

## RGW Overview (radosgw-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [rgw-overview-gateways.json](rgw-overview-gateways.json) | RGW Overview: Gateway Latency & Requests | Average GET/PUT latencies, total requests/sec, GET latencies, and bandwidth consumed by type per RGW instance. | `$cluster`, `$job`, `$rgw_servers` |
| [rgw-overview-bandwidth.json](rgw-overview-bandwidth.json) | RGW Overview: Bandwidth & PUT Latency | Bandwidth by RGW instance and PUT latencies by RGW instance. | `$cluster`, `$job`, `$rgw_servers` |
| [rgw-haproxy.json](rgw-haproxy.json) | RGW: HAProxy Metrics | HTTP response codes, total requests/responses, connection count, and incoming/outgoing byte rates via HAProxy ingress. | `$cluster`, `$job`, `$ingress_service` |

## RGW Sync Overview (radosgw-sync-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [rgw-sync-overview.json](rgw-sync-overview.json) | RGW: Sync Overview | Zone replication throughput, replicated object rate, polling request latency, and unsuccessful replications from the source zone. | `$cluster`, `$job`, `$rgw_servers` |

## RBD Details (rbd-details.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [rbd-details.json](rbd-details.json) | RBD: Image Detail | IOPS, throughput, and average latency for the selected RBD image in the selected pool. | `$cluster`, `$job`, `$pool`, `$image` |

## RBD Overview (rbd-overview.json)

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [rbd-overview-perf.json](rbd-overview-perf.json) | RBD Overview: Performance & Top IOPS | Aggregate RBD IOPS, throughput, average latency, and table of highest-IOPS images. | `$cluster`, `$job` |
| [rbd-overview-tables.json](rbd-overview-tables.json) | RBD Overview: Top Throughput & Latency | Table of RBD images with highest throughput and table of images with highest latency. | `$cluster`, `$job` |

## Common Variables

| Variable | Description | Typical Value |
|---|---|---|
| `$cluster` | Ceph cluster label used in metric labels | e.g. `ceph` |
| `$job` | Prometheus scrape job name for ceph-exporter | e.g. `ceph` |
| `$ceph_hosts` | Individual host selector for host-level dashboards | e.g. `mon1` |
| `$osd_hosts` | OSD host selector for hosts overview | e.g. `osd.*` |
| `$osd` | OSD identifier for device-detail dashboards | e.g. `osd.0` |
| `$pool_name` | Ceph pool name for pool-detail dashboards | e.g. `rbd` |
| `$topk` | Number of top pools to display in pool overview | `15` |
| `$mds_servers` | MDS server selector for CephFS dashboards | e.g. `mds1` |
| `$rgw_servers` | RGW instance selector for RadosGW dashboards | e.g. `rgw1` |
| `$ingress_service` | HAProxy ingress service name for RGW HAProxy panels | e.g. `rgw.default` |
| `$pool` | Pool name for RBD image detail | e.g. `rbd` |
| `$image` | RBD image name for RBD detail dashboards | e.g. `myimage` |
