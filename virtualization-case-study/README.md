# Virtualization & Storage Case Study: Watchdog Security LTD

> **Research write-up, not a hands-on build.** This evaluates virtualization for a client before they commit to a migration. Hands-on Hyper-V work is in the [DHCP/DNS failover lab](../dhcp-dns-failover/) and the [NIC teaming and RAID 1 lab](../nic-teaming-raid1/).

## Scenario

**Client:** Watchdog Security LTD, deciding whether to migrate to virtualization.

**Requirements:**
- High server availability
- Support for mission-critical VMs
- Cost-effective test environments
- Storage redundancy and failover

## Benefits and Risks of Virtualization

| Benefit | Why it matters | Caveat |
|---|---|---|
| Server consolidation | Fewer physical servers means lower space, power, cooling and maintenance costs | All VMs on a host share its resources |
| Availability | VMs can be moved between hosts for maintenance, and clustered VMs restart elsewhere after a host failure | A host failure takes down every VM on it unless the VMs are clustered |
| Fast test environments | VMs can be created, cloned and rolled back in minutes, so patches and applications can be tested safely | Checkpoints are not backups |
| Simpler disaster recovery | VMs can be backed up and replicated as whole units | Replication needs bandwidth and a second site |

**Main risks to plan for:**
- **Compatibility:** some legacy applications and hardware-dependent workloads (for example GPU-heavy apps) do not virtualize well, so test before migrating.
- **Resource bottlenecks:** CPU, RAM, storage I/O and network are shared. Overcommitting memory is the classic failure, for example 10 VMs at 8 GB each on a 64 GB host.
- **Concentrated failure:** one host, switch or storage system failing can affect many VMs, so use clustering, redundant network paths and resilient storage.

## Storage for High Availability

**SAN (storage area network):** hosts share one pool of storage over a dedicated network. This allows live migration and automatic failover between hosts, centralized backup and replication, and independent scaling of storage. The cost is a high initial price, specialist skills and a dependency on the storage network.

**Hyperconverged infrastructure (HCI):** compute and storage run on the same nodes, with local disks pooled by software and data replicated across nodes (Microsoft's version is Storage Spaces Direct). It is simpler and cheaper to start, but it typically needs three or more nodes (two-node clusters are possible with a witness), storage traffic depends on network bandwidth, and capacity scales with compute.

| | SAN | HCI |
|---|---|---|
| Initial cost | High | Moderate |
| Scaling | Storage scales independently | Compute and storage scale together |
| Complexity | High | Low to moderate |
| Best for | Large deployments | Small to medium deployments |

## Capacity Planning Guidelines

These are common rules of thumb, not measurements from a build:

- **CPU:** reserve capacity for the hypervisor, and watch CPU ready time. A 4:1 vCPU-to-core ratio is often cited as an upper limit for general workloads, and less for latency-sensitive ones.
- **Memory:** reserve RAM for the host, avoid overcommitting production VMs, and leave headroom for bursts and growth.
- **Storage:** plan for IOPS, latency and throughput together. Put databases on SSD, and archives and backups on slower disks.

## Recommended Approach

1. **Pilot:** move non-critical workloads (file and print servers) to a two-node cluster with shared storage, and test backup and recovery.
2. **Production migration:** add a SAN or HCI solution and failover clustering, then migrate critical VMs with a tested rollback plan.
3. **Optimization:** right-size VMs, tier storage and monitor continuously.

## Next Steps to Make This Hands-On

- Build a two-node Hyper-V failover cluster and demonstrate live migration
- Configure Hyper-V Replica between two hosts and test a failover
- Document resource usage across the lab VMs

## References

- [Hyper-V documentation (Microsoft Learn)](https://learn.microsoft.com/windows-server/virtualization/hyper-v/hyper-v-on-windows-server)
- [Storage Spaces Direct overview (Microsoft Learn)](https://learn.microsoft.com/windows-server/storage/storage-spaces/storage-spaces-direct-overview)
- [Failover clustering overview (Microsoft Learn)](https://learn.microsoft.com/windows-server/failover-clustering/failover-clustering-overview)
