# High Availability Lab: DHCP Failover and Redundant DNS/AD (Catfish Textiles)

A Hyper-V lab built around the Catfish Textiles scenario. Two Windows Server VMs (`svr1` and `svr2`) share DHCP, DNS and Active Directory duties, so name resolution, IP addressing and logons keep working if one server goes down.

## Lab Environment

| Item | Detail |
|---|---|
| Hypervisor | Microsoft Hyper-V (VMs `svr1` and `svr2`) |
| Domain | `catfishtextile.com` |
| svr1 | Primary domain controller, DNS, DHCP |
| svr2 | Additional domain controller, DNS, DHCP failover partner |
| Network | 192.168.0.0/24 |

## The Problem

| If this fails... | ...this happens |
|---|---|
| The only DHCP server | New devices cannot get an IP address |
| The only DNS server | Name resolution stops, so applications and internet access break |
| The only domain controller | Users cannot authenticate |

## The Solution

| Service | Single point of failure | Redundancy added |
|---|---|---|
| DHCP | One DHCP server | DHCP failover between svr1 and svr2 |
| DNS | One DNS server | AD-integrated zones served by both domain controllers |
| Authentication | One domain controller | A second domain controller |
| AD database | One copy | Multi-master replication between the two DCs |

## Implementation

### Phase 1: Server setup (both servers)
- Renamed the servers, set static IP addresses, set date/time and regional settings
- Verified connectivity between the two servers
- Installed the AD DS, DNS and DHCP roles

### Phase 2: Active Directory
- **svr1:** created a new forest, `catfishtextile.com` (Windows Server 2016 forest and domain functional levels), and set a DSRM password. DNS was installed during promotion.
- **svr2:** joined the existing domain as an **additional domain controller** using domain administrator credentials. AD replication between the two servers was established automatically.

![Promoting svr2 to an additional domain controller](images/dc-promotion-svr2.png)

### Phase 3: DNS
- Created AD-integrated forward and reverse lookup zones on svr1. Because they are AD-integrated, they replicate to svr2 automatically and either server can accept updates, so no secondary zones or zone transfers are needed.
- Configured forwarders: 8.8.8.8 and 8.8.4.4
- Set clients to use both DNS servers, so if the first does not answer they fall back to the second

### Phase 4: DHCP failover
- Created the scope on svr1: 192.168.0.0/24, 8-day lease, DNS server options listing both svr1 and svr2
- Configured a failover relationship between svr1 and svr2:
  - **Name:** `Catfish-DHCP-Failover`
  - **Mode:** load balance, 50/50. In hot-standby mode one server would sit idle until the other failed.
  - **Maximum client lead time:** 1 hour, which stops both servers handing out the same address
  - **Shared secret:** configured, to authenticate the failover partners

![DHCP console on svr1 and svr2 showing the same scope](images/dhcp-scopes.png)

### Phase 5: Failover testing

**DNS:**
1. Configured a client with both DNS servers and confirmed resolution
2. Stopped the DNS service on svr1 and confirmed resolution continued through svr2
3. Restarted the service on svr1 and confirmed it came back

**DHCP:**
1. Released and renewed the client's IP to confirm DHCP worked
2. Stopped the DHCP service on svr1, then released and renewed again
3. Confirmed svr2 issued the address and that the lease database was in sync

## Troubleshooting Notes

| Problem | What to check |
|---|---|
| DHCP failover out of sync | Failover status in the DHCP console; TCP port 647 open between servers; matching shared secret; force a sync with `Invoke-DhcpServerv4FailoverReplication` |
| DNS changes not appearing on the other server | Both servers are DCs; zones are AD-integrated; `repadmin /replsummary`, then `repadmin /syncall` |
| Clients not failing over | Client has both DNS servers (`ipconfig /all`); DHCP scope options list both; test with `nslookup` against each server |

## Lessons Learned

1. **DHCP failover needs planning:** the two servers must coordinate address allocation.
2. **Load balance vs hot standby:** load balance uses both servers; hot standby is more conservative.
3. **Client configuration matters:** clients only fail over to DNS servers they know about.
4. **Test it:** redundancy that has never been failed over is an assumption.

## Future Improvements

- Capture screenshots of the failover relationship status and of each failover test
- Add a second subnet using multiple scopes
- Add DNSSEC
- Place the servers in separate sites for geographic redundancy
- Add monitoring and alerting for replication and failover health

## References

- [DHCP failover overview (Microsoft Learn)](https://learn.microsoft.com/windows-server/networking/technologies/dhcp/dhcp-failover)
- [Active Directory replication concepts (Microsoft Learn)](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)
