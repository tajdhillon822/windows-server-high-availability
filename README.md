# Windows Server High Availability Labs

Hands-on Hyper-V labs on removing single points of failure in a small Windows Server environment, plus a written case study on virtualization and storage options.

## Contents

| Project | Type | What it covers |
|---|---|---|
| [DHCP failover and redundant DNS/AD](dhcp-dns-failover/) | Hands-on lab | DHCP failover between two servers, AD-integrated DNS, a second domain controller |
| [NIC teaming and RAID 1](nic-teaming-raid1/) | Hands-on lab | NIC teaming, a mirrored system volume (RAID 1), dual domain controllers running DNS and DHCP |
| [Virtualization case study](virtualization-case-study/) | Research write-up | Benefits and risks of virtualization, SAN vs hyperconverged storage, capacity planning guidelines (not a hands-on build) |

## Why These Labs

A single server, network card or disk can take a whole service down. Each lab removes one of those single points of failure:

- **Services:** a second DHCP server and a second domain controller keep addressing and name resolution available if one server fails
- **Network:** a NIC team keeps a server reachable if one network adapter or cable fails
- **Storage:** a mirrored volume keeps the system running if one disk fails

## Environment

All labs were built on **Microsoft Hyper-V** with Windows Server virtual machines. Each lab folder has its own README with the configuration steps and screenshots.

## Skills Demonstrated

Active Directory Domain Services • DNS (AD-integrated zones) • DHCP failover • NIC teaming • RAID 1 (mirrored volumes) • Hyper-V virtual networking • Documentation of technical work
