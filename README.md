# Enterprise Network Implementation and Troubleshooting

[cite_start]This repository documents the complete configuration, implementation, and troubleshooting of a small enterprise network utilizing Cisco Packet Tracer[cite: 2324]. [cite_start]The network simulates a headquarters (HQ) connected to two branch offices via routed links, demonstrating a secure, fully converged routing and switching environment[cite: 2329, 2330].

---

## Network Topology & Architecture
The logical and physical topology consists of:
* [cite_start]**Routers:** 3 Cisco Routers (R1, R2, R3) handling WAN routing and inter-branch communication[cite: 2326].
* [cite_start]**Switches:** 3 Cisco Switches (SW1, SW2, SW3) providing Layer 2 access[cite: 2326].
* [cite_start]**End Devices:** 3 End-user PCs and 1 centralized DNS Server (192.168.5.100)[cite: 2326, 2385].
* [cite_start]**Addressing:** A structured IP addressing scheme utilizing /24 subnets for LANs and /30 subnets for point-to-point router links[cite: 2359, 2361, 2365].

---

## Implementation Lifecycle

### Phase 1: Device Configuration & Security Initialization
* [cite_start]Applied unique hostnames across all network infrastructure devices[cite: 2388].
* [cite_start]Configured interface IP addresses and enforced administrative link activation via the `no shutdown` command[cite: 2388, 2389].
* [cite_start]Implemented essential device security, including `enable secret` utilizing MD5 encryption, console line passwords, and VTY (Telnet/SSH) access controls[cite: 2390, 2468].
* [cite_start]Enabled DNS client services (`ip domain-lookup` and `ip name-server`) on all routers for hostname resolution[cite: 2392, 2423].

### Phase 2: Dynamic Routing (OSPF)
* [cite_start]Deployed Open Shortest Path First (OSPF) Area 0 across R1, R2, and R3 to dynamically route traffic between the HQ and branch offices[cite: 2398].
* [cite_start]Advertised all connected networks using wildcard masks and verified OSPF neighbor adjacencies and the Link State Database (LSDB)[cite: 3100, 3101, 3102].
* [cite_start]Achieved full end-to-end ICMP connectivity across all subnets[cite: 3103].

### Phase 3: Layer 2 Switching Configuration
* [cite_start]Configured management IP addresses on VLAN 1 for SW1, SW2, and SW3 to enable remote administration[cite: 3169].
* [cite_start]Set default gateways on all switches pointing to their respective local router interfaces[cite: 3169].
* [cite_start]Validated physical topology and MAC learning utilizing Cisco Discovery Protocol (CDP) and ARP tables[cite: 3171, 3172].

---

## Advanced Troubleshooting Scenarios (Phase 4)
A critical component of this project involved intentionally creating and resolving network faults to validate analytical troubleshooting methodologies:

1.  [cite_start]**Administratively Down Interfaces:** Identified disconnected networks using `show ip interface brief` and restored Layer 1/2 connectivity utilizing the `no shutdown` command[cite: 3775, 3874, 3875].
2.  [cite_start]**Subnet & IP Mismatches:** Utilized `traceroute` to isolate routing failures caused by incorrect IP assignments, correcting the subnet boundaries to restore OSPF adjacencies[cite: 3776, 4104, 4120].
3.  [cite_start]**Routing Protocol Failures:** Diagnosed missing OSPF routes in the routing table (missing "O" designated routes) caused by a deleted OSPF process, and successfully reconfigured `router ospf 1`[cite: 3779, 4201, 4216].
4.  [cite_start]**DNS Resolution Errors:** Troubleshot hostname ping failures by re-enabling `ip domain-lookup` and verifying the correct `ip name-server` configuration, restoring domain name resolution[cite: 3782, 4241, 4254].

---

## Key Technologies Demonstrated
* [cite_start]**Routing Protocols:** OSPFv2 (Area 0), Static Routing[cite: 2396, 2398].
* [cite_start]**Switching:** VLAN Management, MAC Address Learning, CDP[cite: 2402, 2403, 2404].
* [cite_start]**Security & Administration:** Password Encryption, Access Verification, ARP caching[cite: 2390, 2406].
* [cite_start]**Diagnostics:** ICMP (Ping), Traceroute, advanced `show` command analysis (`show ip route`, `show ip ospf neighbor`)[cite: 2413, 2414].
