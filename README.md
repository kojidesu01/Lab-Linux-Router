
# N06 — Linux Router Lab

## 1. Project Overview

This project demonstrates fundamental network routing concepts using Linux Network Namespaces to simulate two separate LANs connected through a Linux router.

The entire network runs on a single Linux machine without requiring physical networking equipment or virtual machines.

The project focuses on configuring, testing, and troubleshooting network connectivity while analyzing packet behavior at the network layer.

### Objectives

- Build an isolated network environment using Linux Network Namespaces.
- Connect network devices using virtual Ethernet (veth) interfaces.
- Configure IPv4 addressing and default gateways.
- Understand routing tables and Longest Prefix Match (LPM).
- Configure and test IPv4 forwarding.
- Analyze packet forwarding using tcpdump.
- Understand TTL and ICMP behavior.
- Investigate network paths using traceroute.
- Develop practical network troubleshooting skills.

---

## 2. Network Topology

```text
        LAN A                         LAN B
    10.10.1.0/24                  10.10.2.0/24

+--------------+    +--------------------+    +--------------+
|     PC-A     |    |    Linux Router    |    |     PC-B     |
|              |    |                    |    |              |
| 10.10.1.10   |    |                    |    | 10.10.2.10   |
|              |    |                    |    |              |
|   veth-pca   |----| veth-ra    veth-rb |----|   veth-pcb   |
+--------------+    +--------------------+    +--------------+
                     10.10.1.1  10.10.2.1

Default Gateway:                             Default Gateway:
10.10.1.1                                    10.10.2.1
```

### Network Namespaces

| Device | Network Namespace |
|--------|-------------------|
| PC-A | n06-pca |
| Router | n06-router |
| PC-B | n06-pcb |

### IP Addressing Table

| Device | Interface | IP Address | Default Gateway |
|--------|-----------|------------|-----------------|
| PC-A | veth-pca | 10.10.1.10/24 | 10.10.1.1 |
| Router | veth-ra | 10.10.1.1/24 | N/A |
| Router | veth-rb | 10.10.2.1/24 | N/A |
| PC-B | veth-pcb | 10.10.2.10/24 | 10.10.2.1 |

---

## 3. Requirements

### Environment

- Linux (Ubuntu/Xubuntu)
- Root or sudo privileges
- Linux Network Namespace support

### Tools

| Tool | Purpose |
|------|---------|
| iproute2 | Network namespace, interface, and routing configuration |
| ping | Network connectivity testing |
| sysctl | Linux kernel parameter configuration |
| tcpdump | Packet capture and analysis |
| traceroute | Network path discovery |
| Bash | Automated lab setup |

Install the required tools:

```bash
sudo apt update
sudo apt install iproute2 iputils-ping tcpdump traceroute
```

---

## 4. Getting Started

### Step 1 — Set Up the Lab

Run the provided setup script:

```bash
sudo bash setup_lab.sh
```

The script performs the following operations:

- Creates three network namespaces.
- Creates two virtual Ethernet pairs.
- Assigns interfaces to their respective namespaces.
- Configures IPv4 addresses.
- Activates network and loopback interfaces.
- Configures default gateways.
- Enables IPv4 forwarding on the router.

### Step 2 — Verify Network Namespaces

```bash
sudo ip netns list
```

Expected namespaces:

```text
n06-pca
n06-router
n06-pcb
```

### Step 3 — Verify IP Addresses

```bash
sudo ip -n n06-pca addr show
sudo ip -n n06-router addr show
sudo ip -n n06-pcb addr show
```

---

## 5. Lab 01 — Network Topology and Connectivity

### Objective

Create two independent LANs and connect them through a Linux router.

### Test PC-A to Router

```bash
sudo ip netns exec n06-pca ping -c 2 10.10.1.1
```

### Test PC-B to Router

```bash
sudo ip netns exec n06-pcb ping -c 2 10.10.2.1
```

### Test Inter-Network Connectivity

```bash
sudo ip netns exec n06-pca ping -c 2 10.10.2.10
```

### Results

| Source | Destination | Packet Loss | Status |
|--------|-------------|-------------|--------|
| PC-A | Router (LAN A) | 0% | PASS |
| PC-B | Router (LAN B) | 0% | PASS |
| PC-A | PC-B | 0% | PASS |

### Key Takeaways

- Network namespaces provide isolated network environments.
- A veth pair acts as a virtual Ethernet connection.
- Each namespace maintains its own network interfaces and routing table.
- A router allows communication between different IP networks.

---

## 6. Lab 02 — Linux Routing and IP Forwarding

### Objective

Understand how Linux selects routes and forwards packets between different networks.

### 6.1 Routing Table

Inspect the routing table on the router:

```bash
sudo ip -n n06-router route show
```

Result:

```text
10.10.1.0/24 dev veth-ra proto kernel scope link src 10.10.1.1
10.10.2.0/24 dev veth-rb proto kernel scope link src 10.10.2.1
```

Both LANs are directly connected to the router. Therefore, additional static routes are not required for communication between these two networks.

### 6.2 Route Lookup

Inspect the route selected by PC-A when communicating with PC-B:

```bash
sudo ip -n n06-pca route get 10.10.2.10
```

Result:

```text
10.10.2.10 via 10.10.1.1 dev veth-pca src 10.10.1.10
```

Explanation:

| Field | Description |
|-------|-------------|
| 10.10.2.10 | Destination IP address |
| via 10.10.1.1 | Next-hop IP address |
| dev veth-pca | Outgoing network interface |
| src 10.10.1.10 | Selected source IP address |

### 6.3 Longest Prefix Match (LPM)

When multiple routes match a destination IP address, the router generally selects the most specific matching network prefix within the applicable routing table.

Example:

```text
Destination: 10.10.1.70

10.10.0.0/16
10.10.1.0/24
10.10.1.64/26
0.0.0.0/0
```

Selected route:

```text
10.10.1.64/26
```

The /26 route is selected because it has the longest matching prefix.

The default route (0.0.0.0/0) acts as a fallback when no more specific route matches.

### 6.4 IP Forwarding Experiment

Check the current IPv4 forwarding status:

```bash
sudo ip netns exec n06-router sysctl net.ipv4.ip_forward
```

Disable IPv4 forwarding:

```bash
sudo ip netns exec n06-router sysctl -w net.ipv4.ip_forward=0
```

Test connectivity:

```bash
sudo ip netns exec n06-pca ping -c 2 10.10.1.1
sudo ip netns exec n06-pca ping -c 2 10.10.2.10
```

Re-enable IPv4 forwarding:

```bash
sudo ip netns exec n06-router sysctl -w net.ipv4.ip_forward=1
```

Test again:

```bash
sudo ip netns exec n06-pca ping -c 2 10.10.2.10
```

### Experimental Results

| IP Forwarding | Source | Destination | Result |
|---------------|--------|-------------|--------|
| Disabled | PC-A | Router | PASS |
| Disabled | PC-A | PC-B | FAIL |
| Enabled | PC-A | PC-B | PASS |

### Analysis

When IPv4 forwarding is disabled, the router can still receive packets addressed to its own IP addresses.

However, it cannot forward transit packets between LAN A and LAN B.

This demonstrates the difference between local packet delivery and packet forwarding.

---

## 7. Lab 03 — Packet Forwarding Analysis

### Objective

Analyze packet behavior as ICMP packets travel through the router.

### 7.1 Capture Traffic on LAN A

Terminal 1:

```bash
sudo ip netns exec n06-router \
tcpdump -ni veth-ra -l -v -c 2 icmp 2>&1 | cat
```

Terminal 2:

```bash
sudo ip netns exec n06-pca ping -c 1 10.10.2.10
```

Observed packet information (abridged):

```text
IP (ttl 64)
10.10.1.10 > 10.10.2.10: ICMP echo request

IP (ttl 63)
10.10.2.10 > 10.10.1.10: ICMP echo reply
```

### 7.2 Capture Traffic on LAN B

Terminal 1:

```bash
sudo ip netns exec n06-router \
tcpdump -ni veth-rb -l -v -c 2 icmp 2>&1 | cat
```

Terminal 2:

```bash
sudo ip netns exec n06-pca ping -c 1 10.10.2.10
```

Observed packet information (abridged):

```text
IP (ttl 63)
10.10.1.10 > 10.10.2.10: ICMP echo request

IP (ttl 64)
10.10.2.10 > 10.10.1.10: ICMP echo reply
```

### 7.3 TTL Analysis

| Packet Type | TTL on veth-ra | TTL on veth-rb |
|-------------|----------------|----------------|
| ICMP Echo Request | 64 | 63 |
| ICMP Echo Reply | 63 | 64 |

Packet flow:

```text
ICMP Echo Request:

PC-A ---- TTL 64 ----> Router ---- TTL 63 ----> PC-B

ICMP Echo Reply:

PC-A <--- TTL 63 ----- Router <--- TTL 64 ----- PC-B
```

Each router normally decreases the IPv4 TTL by one when forwarding a packet.

The ICMP Echo Request and Echo Reply are separate IP packets, each with its own initial TTL.

### 7.4 IP and MAC Address Behavior

During normal routing without NAT:

- The original source IP address remains unchanged.
- The original destination IP address remains unchanged.
- Ethernet source and destination MAC addresses change between routed links.
- TTL decreases as the packet is forwarded through the router.

### Key Takeaways

- TTL prevents IP packets from circulating indefinitely.
- Layer 3 forwarding decreases TTL.
- Normal Layer 2 switching does not decrease IP TTL.
- Packet captures can be used to observe and compare packet behavior at different network interfaces.

---

## 8. Lab 04 — Traceroute and ICMP Analysis

### Objective

Understand how traceroute discovers intermediate routers and identifies the destination host.

### 8.1 Forward Traceroute

Run traceroute from PC-A to PC-B:

```bash
sudo ip netns exec n06-pca \
traceroute -n -m 5 -q 1 10.10.2.10
```

Actual result:

```text
traceroute to 10.10.2.10 (10.10.2.10), 5 hops max, 60 byte packets
 1  10.10.1.1   0.072 ms
 2  10.10.2.10  0.024 ms
```

| Hop | IP Address | Device |
|-----|------------|--------|
| 1 | 10.10.1.1 | Linux Router |
| 2 | 10.10.2.10 | PC-B |

### 8.2 Reverse Traceroute

Run traceroute from PC-B to PC-A:

```bash
sudo ip netns exec n06-pcb \
traceroute -n -m 5 -q 1 10.10.1.10
```

Actual result:

```text
traceroute to 10.10.1.10 (10.10.1.10), 5 hops max, 60 byte packets
 1  10.10.2.1   0.091 ms
 2  10.10.1.10  0.052 ms
```

The same router appears with different IP addresses depending on the source address of its ICMP response.

Traceroute displays responding IP addresses rather than every physical or virtual interface traversed by a packet.

### 8.3 Source Address Selection

Inspect the route from the router to PC-A:

```bash
sudo ip -n n06-router route get 10.10.1.10
```

Actual result:

```text
10.10.1.10 dev veth-ra src 10.10.1.1 uid 0
    cache
```

This shows that Linux selects veth-ra as the outgoing interface and 10.10.1.1 as the preferred source address for locally generated traffic under these lookup conditions.

The source address used in an ICMP error response can also depend on the router's configuration and return path.

### 8.4 Traceroute Packet Capture

Terminal 1:

```bash
sudo ip netns exec n06-router \
tcpdump -ni veth-ra -l -v -c 4 'icmp or udp' 2>&1 | cat
```

Terminal 2:

```bash
sudo ip netns exec n06-pca \
traceroute -n -m 2 -q 1 -w 1 10.10.2.10
```

### Observed Packets

The following output is abridged from the actual packet capture:

```text
Packet 1:
IP (ttl 1, proto UDP)
10.10.1.10.34589 > 10.10.2.10.33434

Packet 2:
IP (ttl 64, proto ICMP)
10.10.1.1 > 10.10.1.10:
ICMP time exceeded in-transit

Packet 3:
IP (ttl 2, proto UDP)
10.10.1.10.39004 > 10.10.2.10.33435

Packet 4:
IP (ttl 63, proto ICMP)
10.10.2.10 > 10.10.1.10:
ICMP udp port 33435 unreachable
```

### Packet Analysis

| Packet | Protocol | TTL | Description |
|--------|----------|-----|-------------|
| 1 | UDP | 1 | Initial probe expires at the router |
| 2 | ICMP | 64 | Router generates Time Exceeded |
| 3 | UDP | 2 | Second probe reaches PC-B |
| 4 | ICMP | 63 | PC-B returns Port Unreachable |

### Traceroute Packet Flow

```text
PC-A                  Router                   PC-B
 |                       |                       |
 |--- UDP (TTL=1) ------>|                       |
 |                       X                       |
 |<-- ICMP Type 11 ------|                       |
 |                       |                       |
 |--- UDP (TTL=2) ------>|                       |
 |                       |--- UDP (TTL=1) ------>|
 |                       |                       |
 |                       |<-- ICMP Type 3 -------|
 |<-- ICMP Type 3 -------|                       |
 |                       |                       |
```

### 8.5 ICMP Message Types

| Message | Type | Code | Description |
|---------|------|------|-------------|
| Echo Request | 8 | 0 | Connectivity request |
| Echo Reply | 0 | 0 | Connectivity response |
| Time Exceeded | 11 | 0 | TTL exceeded in transit |
| Network Unreachable | 3 | 0 | Destination network unreachable |
| Host Unreachable | 3 | 1 | Destination host unreachable |
| Port Unreachable | 3 | 3 | Destination port unavailable |

### 8.6 Why Port Unreachable Indicates Arrival

Traditional UDP traceroute sends probes to high UDP port numbers that typically have no listening application.

When PC-B receives a probe addressed to an unavailable UDP port, it generates an ICMP Destination Unreachable message with Code 3 (Port Unreachable).

In this isolated lab, this response indicates that the probe successfully reached PC-B.

However, in real-world networks, firewalls and intermediate devices may also generate ICMP error messages. Additional evidence may be required to confirm that a packet reached its intended destination.

### 8.7 ICMP Encapsulated Packet Information

ICMP error messages include information from the original packet that caused the error.

Example from the packet capture:

```text
Outer IP Header:
    Source:      10.10.2.10
    Destination: 10.10.1.10
    TTL:         63
    Protocol:    ICMP

Quoted Original IP Header:
    Source:      10.10.1.10
    Destination: 10.10.2.10
    TTL:         1
    Protocol:    UDP
```

The outer TTL belongs to the newly generated ICMP response.

The quoted TTL belongs to the original UDP probe after it passed through the router.

These are two different IP headers and must be interpreted separately.

---

## 9. Network Troubleshooting Guide

| Symptom | Possible Cause | Diagnostic Tool |
|---------|----------------|-----------------|
| Cannot reach default gateway | Incorrect IP configuration or interface down | ip addr, ip link, ping |
| Cannot reach another subnet | Missing route or disabled IP forwarding | ip route, sysctl |
| Incorrect next-hop selection | Routing configuration issue | ip route get |
| ICMP Time Exceeded | TTL expired during forwarding | tcpdump, traceroute |
| UDP Port Unreachable | No listening service or active rejection | tcpdump, ss |
| Traceroute displays incomplete results | Hop limit, filtering, packet loss, or missing responses | traceroute, tcpdump |

A single diagnostic result is not always sufficient to identify the root cause of a network problem.

Combining routing information, connectivity tests, and packet captures provides stronger evidence for troubleshooting.

---

## 10. Lab Cleanup

Stop any running packet capture or other processes inside the lab namespaces.

Remove the network namespaces:

```bash
sudo ip netns del n06-pca
sudo ip netns del n06-router
sudo ip netns del n06-pcb
```

Verify that the namespaces have been removed:

```bash
sudo ip netns list
```

The setup script assumes a clean environment. Remove existing lab namespaces before running it again.

Network namespaces created by this lab are temporary and normally do not persist after a system reboot.

---

## 12. Skills Developed

### Networking

- IPv4 addressing and subnetting
- Layer 3 routing
- Routing table analysis
- Default gateway and next-hop selection
- Longest Prefix Match
- IP forwarding
- ICMP and TTL
- Network path analysis
- Network troubleshooting

### Linux

- Linux Network Namespaces
- Virtual Ethernet interfaces
- iproute2
- Kernel network configuration
- Bash scripting
- Network isolation

### Network Analysis

- Packet capture using tcpdump
- UDP and ICMP analysis
- IP header interpretation
- Packet forwarding analysis
- Traceroute diagnostics

### Cybersecurity Foundation

- Isolated network environments
- Network traffic inspection
- Understanding network boundaries
- Interpreting network errors
- Foundation for firewall configuration and network segmentation

---

## 13. References

- Linux Network Namespaces: https://man7.org/linux/man-pages/man7/network_namespaces.7.html
- Linux IP Route: https://man7.org/linux/man-pages/man8/ip-route.8.html
- Linux IP Sysctl: https://docs.kernel.org/networking/ip-sysctl.html
- tcpdump: https://www.tcpdump.org/manpages/tcpdump.1.html
- Traceroute: https://man7.org/linux/man-pages/man8/traceroute.8.html
- RFC 792 — Internet Control Message Protocol: https://www.rfc-editor.org/rfc/rfc792
- RFC 1812 — Requirements for IP Version 4 Routers: https://www.rfc-editor.org/rfc/rfc1812

---

## Author

**Teeramet Saikham**

Computer Science Student  
Khon Kaen University

Interests: Network Engineering and Cybersecurity

GitHub: https://github.com/kojidesu01
