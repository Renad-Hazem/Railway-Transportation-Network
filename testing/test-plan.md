# Test plan

| # | Test | Device / command | Expected result |
|---|---|---|---|
| 1 | VLANs | `show vlan brief` (MLS1, MLS2, SW1) | VLANs 10, 20, 30, 40, 99 present, ports assigned correctly |
| 2 | Trunks | `show interfaces trunk` | Po1 and SW1 uplinks trunking with the right allowed VLANs |
| 3 | EtherChannel | `show etherchannel summary` | Po1 `SU`, member ports `P`, protocol PAgP |
| 4 | STP | `show spanning-tree vlan 10` | MLS1 root; SW1 port towards MLS2 blocking/alternate |
| 5 | HSRP | `show standby brief` | MLS1 Active, MLS2 Standby for every group |
| 6 | OSPF neighbors | `show ip ospf neighbor` (R1, R2) | R1: MLS1, MLS2, R2 FULL. R2: R1, R3, R4 FULL |
| 7 | OSPF areas | `show ip route ospf` (R3) | `O IA` routes towards Area 0 |
| 8 | Summaries | `show ip route` (R1) | `O IA` 192.168.30.0/24 and 192.168.40.0/24 |
| 9 | EIGRP | `show ip eigrp neighbors` (R1, R5) | Neighbor up; R5 has `D EX` routes and a default route |
| 10 | DHCP | `ipconfig /renew` on a PC in each VLAN | Correct subnet, gateway and DNS |
| 11 | DNS / web | Browse to the ticketing site from a PC | Page loads |
| 12 | NAT/PAT | Ping external server, then `show ip nat translations` (R1) | Translations present, hit counters increase |
| 13 | SSH | `ssh` from IT PC, then from a non-IT PC | IT succeeds, others refused |
| 14 | ACLs | `show access-lists` after traffic | Match counters rise on the intended lines |
| 15 | Port security | `show port-security interface <port>` | Sticky MAC learned, violation count on test |
| 16 | NTP / Syslog | `show ntp status`; check the Syslog server | Synchronized; logs received |
| 17 | HSRP failover | Continuous ping, then shut MLS1 uplink to R1 | Ping continues; MLS2 becomes Active |
| 18 | Failback | Re-enable the uplink | MLS1 Active again (preempt) |
| 19 | End to end | Ping between sites and to the external server | Succeeds except where an ACL blocks by design |
