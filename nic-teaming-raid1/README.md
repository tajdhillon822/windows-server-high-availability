# Network & Storage Redundancy Lab: NIC Teaming, RAID 1 and Dual Domain Controllers (DogFish Entertainment)

A Hyper-V lab for the DogFish Entertainment scenario, a startup worried about downtime when a server fails. Two Windows Server 2022 VMs (`svr1` and `svr2`) are built with redundancy at the network, storage and directory-service levels.

## Lab Environment

| Item | Detail |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| OS | Windows Server 2022 Standard (evaluation) |
| Domain | `DogFish.com` |
| svr1 | 192.168.0.1/24: AD DS, DNS, DHCP |
| svr2 | 192.168.0.2/24: AD DS, DNS, DHCP |
| Client | `CL1`, address assigned by DHCP |
| Network | 192.168.0.0/24 (`LAN1`) |

![Network diagram](images/network-diagram.png)

## Redundancy Layers

| Layer | Failure it protects against | Solution |
|---|---|---|
| Network | One network adapter fails | NIC teaming |
| Storage | One disk fails | RAID 1 (mirrored volume) |
| Authentication | One domain controller fails | Second domain controller |
| Name resolution | One DNS server fails | DNS zones available on both servers |
| IP addressing | One DHCP server fails | DHCP scope on both servers |

## Implementation

### Roles installed
AD DS, DNS and DHCP were installed on the servers.

![Server roles installed on svr1](images/roles-installed.png)

### 1. NIC teaming
A single network adapter is a single point of failure, so each server combines two adapters into one team.

- **svr1:** team `DogFish1`
- **svr2:** team `DogFish2`
- **Members:** `Ethernet` and `Ethernet 2` (10 Gbps virtual adapters), both active
- **Teaming mode:** Switch Independent, which works without any switch configuration
- **Load balancing:** Address Hash

![NIC team on svr1](images/nic-team-svr1.png)
![NIC team on svr2](images/nic-team-svr2.png)

All IP configuration is done on the team interface, not on the individual adapters.

### 2. Second domain controller
svr1 hosts the `DogFish.com` domain. svr2 was promoted to an **additional domain controller** in that domain, so either server can authenticate users.

![Promoting svr2 to a domain controller](images/dc-promotion-svr2.png)

Active Directory Users and Computers shows both SVR1 and SVR2 as domain controllers and global catalog servers in the Default-First-Site-Name site.

![Both servers listed as domain controllers](images/domain-controllers.png)

### 3. DNS
Both servers host the `DogFish.com` forward zone and the `0.168.192.in-addr.arpa` reverse zone. Each zone lists both `svr1` and `svr2` as name servers, so clients can resolve names through either one.

![DNS Manager on svr1 and svr2](images/dns-zones.png)

### 4. DHCP
The `192.168.0.0` scope for DogFish exists on both servers.

![DHCP scope on svr1 and svr2](images/dhcp-scopes.png)

### 5. RAID 1 (disk mirroring)
The system volume `C:` is a **mirrored volume** across two dynamic disks, so the server keeps running if one disk fails. In Disk Management the mirror shows as `Resynching` while the second disk copies the data (6% at the time of the screenshot).

![Mirrored C: volume on svr1 and svr2](images/raid1-mirror.png)

RAID 1 protects against disk failure only. It does not protect against deletion, corruption, malware or disaster, so separate backups are still needed.

## Lessons Learned

1. **Configure networking on the team interface,** not the member adapters.
2. **A mirror takes time to build:** the volume is not fully redundant until resynchronization finishes.
3. **RAID is not a backup.**
4. **Layer the redundancy:** network, storage, authentication, name resolution and addressing each fail separately.

## Future Improvements

- Run and document failover tests for each layer (unplug a NIC while pinging, shut down svr1 and log on through svr2, remove a mirror member)
- Configure DHCP failover between the two servers
- Transfer some FSMO roles to svr2 and document where each role lives
- Add a backup solution and monitoring

## References

- [NIC Teaming (Microsoft Learn)](https://learn.microsoft.com/windows-server/networking/technologies/nic-teaming/nic-teaming)
- [Active Directory replication concepts (Microsoft Learn)](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)
- [Manage disks (Microsoft Learn)](https://learn.microsoft.com/windows-server/storage/disk-management/manage-disks)
- 
