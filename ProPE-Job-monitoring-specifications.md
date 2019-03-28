# Performance Metrics

In the ProPE project the focus is to include metrics which mainly quantify resource utilization.
Below lists specify the name of the metric, what it means, the smallest granularity it is valid for and how these values can be acquired. If one uses `likwid-perfctr` for measuring HPM metrics all below metrics can be acquired using 2 performance  groups: `MEM_DP` and `FLOPS_SP`.

## Basic metrics

* **cpu_load** - accumulated load / node level / kernel fs
* **cpi** - avg cpi of active cores (cores executing instructions) / cpu level / HPM
* **mem_used** - memory capacity used / node level / kernel fs
* **mem_bw** - memory bandwidth / socket level / HPM
* **flops_any** - total flop rate with DP flops scaled up / cpu level / HPM
* **clock** - avg core frequency / cpu level / HPM
* **rapl_power** - core power consumption / socket level / HPM
* **lustre_bw** - total lustre fs bandwidth / node level / kernel fs
* **ib_bw** - total infiniband or omnipath bandwidth / node level / kernel fs

## Extended metrics

* **flops_sp** - SP flop rate / cpu level / HPM
* **flops_dp** - DP flop rate / cpu level / HPM
* **eth_read_bw** - Ethernet read bandwidth / node level / kernel fs
* **eth_write_bw** - Ethernet write bandwidth / node level / kernel fs
* **lustre_read_bw** - Lustre read bandwidth / node level / kernel fs
* **lustre_write_bw** - Lustre write bandwidth / node level / kernel fs
* **lustre_read_req**- Lustre read requests  / node level / kernel fs
* **lustre_write_req** - Lustre write requests / node level / kernel fs
* **lustre_inodes** - Lustre inodes / node level / kernel fs
* **lustre_accesses** - Lustre open close / node level / kernel fs
* **lustre_fsync** - Lustre fsync / node level / kernel fs
* **lustre_create** - Lustre create / node level / kernel fs
* **ib_read_bw** - Infiniband, Omnipath read bandwidth / node level / kernel fs
* **ib_write_bw** - Infiniband, Omnipath write bandwidth / node level / kernel fs
* **ib_congestion** - Infiniband, Omnipath congestion / node level / kernel fs



