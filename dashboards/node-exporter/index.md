# Node Exporter Dashboard Index

Individual panels from the [Node Exporter Full](https://grafana.com/grafana/dashboards/1860) Grafana dashboard,
split into grafatui-compatible JSON files with at most 4 panels each.

| Dashboard File | Title | Description | Variables |
|---|---|---|---|
| [quick-cpu-gauges.json](quick-cpu-gauges.json) | Quick: CPU & Memory Gauges | PSI pressure bar gauge, CPU busy %, system load average, and RAM used % at a glance. | `$job`, `$node` |
| [quick-swap-fs-gauges.json](quick-swap-fs-gauges.json) | Quick: Swap, Filesystem & System Stats | SWAP used %, root filesystem used %, CPU core count, and system uptime. | `$job`, `$node` |
| [quick-system-totals.json](quick-system-totals.json) | Quick: System Capacity Totals | Total sizes for root filesystem, RAM, and swap — a snapshot of system capacity. | `$job`, `$node` |
| [basic-cpu-mem-net-disk.json](basic-cpu-mem-net-disk.json) | Basic CPU, Memory, Network & Disk | Four time-series panels: CPU usage, memory usage, network traffic (rx/tx), and disk space used. | `$job`, `$node` |
| [cpu-memory-overview.json](cpu-memory-overview.json) | CPU & Memory Overview | Detailed CPU mode breakdown, memory stack, network traffic bytes, and disk space utilisation. | `$job`, `$node` |
| [disk-io-detail.json](disk-io-detail.json) | Disk I/O Detail | Disk IOps, read/write throughput, I/O utilisation, and CPU time spent in guest VMs. | `$job`, `$node`, `$diskdevices` |
| [memory-meminfo-active.json](memory-meminfo-active.json) | Memory: Active, Committed & Dirty | Memory active/inactive, committed memory, active/inactive detail, and writeback/dirty bytes. | `$job`, `$node` |
| [memory-meminfo-mapped.json](memory-meminfo-mapped.json) | Memory: Shared, Slab & Vmalloc | Memory shared/mapped, slab allocator, vmalloc usage, and bounce buffer memory. | `$job`, `$node` |
| [memory-meminfo-hugepages.json](memory-meminfo-hugepages.json) | Memory: Anonymous, Kernel & HugePages | Anonymous memory, kernel/CPU memory, HugePages counter, and HugePages size. | `$job`, `$node` |
| [memory-meminfo-misc.json](memory-meminfo-misc.json) | Memory: DirectMap, Unevictable & NFS | DirectMap pages, unevictable/MLocked memory, and NFS-related memory usage. | `$job`, `$node` |
| [memory-vmstat.json](memory-vmstat.json) | Memory Vmstat | Pages in/out, swap pages in/out, page faults (minor/major/pgfault), and OOM killer events. | `$job`, `$node` |
| [system-timesync.json](system-timesync.json) | System Timesync | NTP/PTP clock drift, PLL frequency adjustment, sync status (0/1), and miscellaneous timesync counters. | `$job`, `$node` |
| [system-processes-states.json](system-processes-states.json) | System Process States & Memory | Process status counts, process states, fork rate, and process virtual/RSS memory. | `$job`, `$node` |
| [system-processes-limits.json](system-processes-limits.json) | System Process & Thread Limits | PID count vs limit, scheduler run/wait stats, and thread count vs limit. | `$job`, `$node` |
| [system-misc-load.json](system-misc-load.json) | System Load & CPU Frequency | Context switches/interrupts, 1/5/15-min load averages, CPU frequency scaling, and PSI stall info. | `$job`, `$node` |
| [system-misc-interrupts.json](system-misc-interrupts.json) | System Interrupts & Entropy | Hardware interrupt detail, CPU scheduler timeslices per CPU, available entropy, and CPU user/system time. | `$job`, `$node` |
| [system-misc-fds.json](system-misc-fds.json) | System File Descriptors | Open file descriptors vs the system-wide limit over time. | `$job`, `$node` |
| [hardware-misc.json](hardware-misc.json) | Hardware Misc | Hardware thermal zone temperatures, cooling device throttle state, and power supply metrics. | `$job`, `$node` |
| [systemd.json](systemd.json) | Systemd Units | Systemd socket count and unit state totals (active, failed, inactive, etc.). | `$job`, `$node` |
| [storage-disk-iops.json](storage-disk-iops.json) | Storage Disk IOps & Throughput | Disk IOps completed, read/write data rate, average I/O wait time, and average queue size. | `$job`, `$node` |
| [storage-disk-detail.json](storage-disk-detail.json) | Storage Disk Queue & Discards | Merged read/write requests, time spent doing I/Os, instantaneous queue size, and discard IOps. | `$job`, `$node` |
| [storage-filesystem-space.json](storage-filesystem-space.json) | Storage Filesystem Space & Inodes | Available filesystem space, free inodes, open file descriptors vs limit, and total inode count. | `$job`, `$node` |
| [storage-filesystem-status.json](storage-filesystem-status.json) | Storage Filesystem Status | Filesystem read-only flag and device error state — useful for spotting degraded mounts. | `$job`, `$node` |
| [network-traffic-packets.json](network-traffic-packets.json) | Network Traffic: Packets & Errors | Per-interface packets rx/tx, transmission errors, dropped packets, and compressed traffic. | `$job`, `$node` |
| [network-traffic-misc.json](network-traffic-misc.json) | Network Traffic: Multicast, FIFO & Frame | Multicast packets, FIFO overruns, frame alignment errors, and carrier errors per interface. | `$job`, `$node` |
| [network-link-stats.json](network-link-stats.json) | Network Link: Collisions, Conntrack & ARP | Collision count, netfilter conntrack entries, ARP table entries, and interface MTU. | `$job`, `$node` |
| [network-interface-params.json](network-interface-params.json) | Network Interface Parameters | Link speed, transmit queue length, softnet processed packets, and softnet out-of-quota events. | `$job`, `$node` |
| [network-status.json](network-status.json) | Network Operational Status | Per-interface operational link status (up/down) over time. | `$job`, `$node` |
| [network-sockstat-protocols.json](network-sockstat-protocols.json) | Network Sockstat: TCP, UDP & Memory | TCP socket states (alloc/tw/inuse/orphan/mem), UDP socket count, FRAG/RAW sockets, and socket memory. | `$job`, `$node` |
| [network-sockstat-used.json](network-sockstat-used.json) | Network Sockstat: Total Used | Total number of sockets in use across all protocol families. | `$job`, `$node` |
| [network-netstat-ip-icmp.json](network-netstat-ip-icmp.json) | Netstat: IP & ICMP | IP in/out octets, IP forwarding, ICMP in/out messages, and ICMP error counts. | `$job`, `$node` |
| [network-netstat-udp-tcp.json](network-netstat-udp-tcp.json) | Netstat: UDP & TCP Traffic | UDP in/out datagrams, UDP errors, TCP segments in/out, and TCP retransmit/error counts. | `$job`, `$node` |
| [network-netstat-tcp-detail.json](network-netstat-tcp-detail.json) | Netstat: TCP Connections & State | TCP active/passive opens and CurrEstab, SYN cookie stats, direct state transitions, and TCP stat counters. | `$job`, `$node` |
| [node-exporter-meta.json](node-exporter-meta.json) | Node Exporter Scrape Metrics | Node exporter scrape duration per collector and scrape success/failure counts. | `$job`, `$node` |

## Variables

All dashboards use template variables resolved at query time:

| Variable | Description | Default |
|---|---|---|
| `$job` | Prometheus job label that identifies node_exporter targets | `node` |
| `$node` | Node instance label (host:port) to filter metrics to a single node | `localhost:9100` |
| `$diskdevices` | Regex matching disk device names (used by disk I/O panels) | `[a-z]+\|nvme[0-9]+n[0-9]+\|mmcblk[0-9]+` |

