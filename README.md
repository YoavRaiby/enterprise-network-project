# 🌐 Multi-Site Enterprise Network — VeriFruit

**Final project · Practical Engineer diploma in Communication Systems (Kinneret College, 2025)**

Design and full configuration of a secure enterprise network for *VeriFruit*, a fictional agri-tech company with three branches: **Tel Aviv**, **Mitzpe Ramon** and **California**. Built and tested end to end in **Cisco Packet Tracer**, and documented in a 166-page project book.

> 📂 Open [`yoav_raiby_final_packet.pkt`](./yoav_raiby_final_packet.pkt) in Cisco Packet Tracer to explore the full topology.

---

## 🗺️ Architecture

| Branch | Highlights |
|---|---|
| **Tel Aviv** (HQ) | Hierarchical Core / Distribution / Access design · VLANs + VTP (with pruning) · 802.1Q trunks · HSRP gateway redundancy · STP · Layer 3 switching with SVIs · server farm |
| **Mitzpe Ramon** | IP routing on L3 switches · redundant DHCP servers · STP + HSRP · **EIGRP** · NAT |
| **California** | DHCP · Port Security · **OSPF** |
| **Between sites** | **BGP** connecting the three branches · site-to-site **IPsec / GRE VPN** |
| **Edge security** | **Cisco ASA** firewall with security levels, DMZ, NAT and dedicated ACLs |

## 🧰 Technologies

- **Switching:** VLAN · VTP · 802.1Q · STP (PortFast, BPDU Guard, Root Guard) · EtherChannel · Layer 3 switch / SVI
- **Routing:** EIGRP · OSPF · BGP · NAT/PAT
- **Redundancy:** HSRP · redundant DHCP servers
- **Security:** ACLs · Port Security · DHCP Snooping · AAA with TACACS+ · SSH · IPsec VPN · Cisco ASA firewall + DMZ
- **Services:** DHCP · DNS · Web · Mail · FTP · TFTP · Syslog · NTP

## 🔧 Troubleshooting highlights

Every branch had its own problems, and each one is documented in the project book with its fix. Two examples:

- **HSRP (Tel Aviv):** some HSRP commands didn't behave as expected on VLAN interfaces. I checked where HSRP was configured and rebuilt the configuration on the right interfaces.
- **NAT (Mitzpe Ramon):** private addresses weren't being translated. Using `show ip nat statistics` and `debug ip nat`, I found the wrong interface was marked as `inside` and fixed it.

## 🧪 Configuration samples

Real snippets from the Tel Aviv HQ, in [`configs/tel-aviv`](./configs/tel-aviv):

| File | What it shows |
|---|---|
| [`hsrp-r1.cfg`](./configs/tel-aviv/hsrp-r1.cfg) / [`hsrp-r2.cfg`](./configs/tel-aviv/hsrp-r2.cfg) | Router-on-a-stick with HSRP **load sharing**: each router is active for half of the VLANs and standby for the other half |
| [`stp-distribution.cfg`](./configs/tel-aviv/stp-distribution.cfg) | Rapid PVST+ with per-VLAN root placement aligned to the HSRP active router, plus Root Guard |
| [`access-switch.cfg`](./configs/tel-aviv/access-switch.cfg) | Department VLANs, unused ports shut in a black-hole VLAN, PortFast + BPDU Guard |

Aligning the STP root with the HSRP active gateway for the same VLAN means traffic never crosses an extra switch to reach its gateway, and both routers carry traffic instead of one sitting idle.

## 🧩 Practice labs

Smaller Packet Tracer labs from the communication systems courses, in [`labs`](./labs). Each one focuses on a single technology that the final project combines.

| Lab | Topic |
|---|---|
| [`ospf.pkt`](./labs/ospf.pkt) | OSPF single-area routing |
| [`eigrp-rip.pkt`](./labs/eigrp-rip.pkt) | EIGRP and RIP |
| [`vtp.pkt`](./labs/vtp.pkt) | VTP server/client VLAN propagation |
| [`router-on-a-stick-dot1q.pkt`](./labs/router-on-a-stick-dot1q.pkt) | Inter-VLAN routing over an 802.1Q trunk |
| [`stp.pkt`](./labs/stp.pkt) | Spanning Tree root election and port roles |
| [`dhcp.pkt`](./labs/dhcp.pkt) | DHCP server and relay |
| [`nat.pkt`](./labs/nat.pkt) | NAT / PAT |
| [`aaa-tacacs.pka`](./labs/aaa-tacacs.pka) | AAA authentication with TACACS+ |
| [`year1-summary-exercise.pkt`](./labs/year1-summary-exercise.pkt) | First-year summary exercise combining switching and routing |

## 📚 References

Cisco Networking Academy · Cisco IOS configuration guides · Wendell Odom, *CCNA 200-301 Official Cert Guide* · RFC 1918 · RFC 2328 (OSPFv2) · Chris Sanders, *Practical Packet Analysis* · Cisco ASA documentation

---

**Author:** Yoav Raiby · [LinkedIn](https://www.linkedin.com/in/yoav-raiby) · [GitHub](https://github.com/YoavRaiby)
