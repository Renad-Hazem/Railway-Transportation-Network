# Railway Transportation Network

CCNA university project: a Cisco Packet Tracer design for a railway company connecting its
headquarters, three railway stations, a maintenance depot and an ISP.

> **Status:** complete and tested in Cisco Packet Tracer. Open `packet-tracer/railway.pkt`.

## Topology

![Topology](docs/images/topology-1.png)

| Site                           | Devices                                                               |
| ------------------------------ | --------------------------------------------------------------------- |
| Headquarters (HQ)              | R1, MLS1, MLS2, SW1, DHCP/DNS, Ticketing/Web, Syslog/NTP servers, PCs |
| Central, North, South stations | R2 (ABR), R3, R4, SW2, SW3, SW4, department PCs                       |
| Maintenance depot + ISP        | R5, SW5, engineering PCs, maintenance server, R6, external web server |

## Technologies

| Area               | Implementation                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------ |
| Switching          | VLANs, 802.1Q trunks, access ports, Rapid-PVST                                             |
| Redundancy         | EtherChannel (PAgP) between MLS1/MLS2, HSRP with interface tracking                        |
| Inter-VLAN routing | SVIs on MLS1/MLS2 (HQ), router-on-a-stick on R2-R5                                         |
| Routing            | OSPF multi-area (Area 0 backbone, Area 10 North, Area 20 South), EIGRP AS 100 in the depot |
| Boundaries         | R2 = OSPF ABR with area summaries; R1 = ASBR with mutual OSPF/EIGRP redistribution         |
| Internet edge      | NAT/PAT and default route on R1 towards the ISP router R6                                  |
| Services           | Centralized DHCP (relay via `ip helper-address`), DNS, web, NTP, Syslog                    |
| Security           | SSH, VTY ACL, inter-VLAN ACLs, port security (sticky, restrict)                            |

## Addressing (overview)

VLSM inside a private `192.168.0.0/16` plan. Full subnet tables are in the documentation.

| Block            | Use                                      |
| ---------------- | ---------------------------------------- |
| 192.168.10.0/24  | HQ                                       |
| 192.168.20.0/24  | Central station                          |
| 192.168.30.0/24  | North station (OSPF Area 10, summarized) |
| 192.168.40.0/24  | South station (OSPF Area 20, summarized) |
| 192.168.50.0/24  | Maintenance depot (EIGRP)                |
| 192.168.100.0/24 | Point-to-point /30 links                 |
| 192.168.200.0/29 | ISP LAN (simulated Internet)             |
| 192.168.255.0/24 | Loopbacks (router IDs)                   |

## Repository layout

```
docs/             project report (.docx) and topology screenshots
packet-tracer/    railway.pkt
configs/          sanitized running-configs per device
testing/          test plan with commands and expected results
```

## Testing

See [testing/test-plan.md](testing/test-plan.md).

## Author

<Renad Hazem> - designed, configured and tested the whole network.

## Notes

- Packet Tracer 2911 routers use HWIC-2T serial modules for the R1-R5 and R1-R6 WAN links.
- Educational project; credentials in the lab are not real.
