# Understanding Quality of Service (QoS) & Implementing Traffic Shaping in Containerlab

## 1. What is Quality of Service (QoS) and Why Is It Used in Network Design?

**Quality of Service (QoS)** is a set of technologies, mechanisms, and architectural policies used to manage network resources by controlling **bandwidth**, **latency**, **jitter**, and **packet loss** for different types of traffic.

By default, IP networks operate on a **Best-Effort** model: every packet is placed into a single First-In, First-Out (FIFO) queue and forwarded without regard to what application generated it. When a link becomes congested (e.g., a $10\text{ Gbps}$ LAN funneling into a $100\text{ Mbps}$ WAN circuit), a single large file backup or software update can fill the egress buffer, causing interactive voice calls, video conferences, or critical control-plane traffic to suffer severe delay or drops.

### The Four Core Metrics QoS Manages

* **Bandwidth (Throughput):** The guaranteed minimum (or capped maximum) data rate allocated to a specific traffic class (measured in bps, Kbps, or Mbps).
* **Latency (Delay):** The end-to-end time required for a packet to travel from source to destination. Interactive applications typically require $< 150\text{ ms}$ one-way latency.
* **Jitter (Delay Variation):** The variation in packet arrival times. Real-time audio/video streams require low jitter ($< 30\text{ ms}$) to prevent choppy playback and buffer underruns.
* **Packet Loss:** The percentage of packets dropped due to buffer tail-drops during congestion. While TCP retransmits lost packets, real-time UDP streams (VoIP/RTP) cannot retransmit without breaking conversation flow.

### Core QoS Mechanisms (The DiffServ Pipeline)

Modern enterprise and service provider networks rely on **Differentiated Services (DiffServ)**, which processes packets through four sequential stages on a router interface:

1. **Classification:** Identifying traffic flows using Layer 2–4 headers (e.g., source/destination IP, TCP/UDP port numbers, protocol type, or existing DSCP markings).
2. **Marking:** Writing a priority value directly into the IP header's **DSCP (Differentiated Services Code Point)** field (the upper 6 bits of the 8-bit ToS/Traffic Class byte) so downstream routers can recognize the packet's priority without re-inspecting Layer 4 ports.
   * **EF (`DSCP 46` / `0xb8`):** *Expedited Forwarding* — Reserved for low-latency, real-time traffic (e.g., VoIP, real-time telemetry).
   * **AF41 (`DSCP 34` / `0x88`):** *Assured Forwarding* — Reserved for mission-critical business applications or interactive video.
   * **BE / CS0 (`DSCP 0` / `0x00`):** *Best Effort* — Default class for standard web browsing, bulk backups, and non-critical downloads.
3. **Policing & Shaping:**
   * **Policing:** Drops (or re-marks) packets immediately when a flow exceeds its configured rate. Common at ISP ingress boundaries.
   * **Shaping:** Buffers excess packets in memory queues and smooths transmission to match an upstream bandwidth limit—preventing abrupt TCP global synchronization and upstream ISP policing drops.
4. **Queuing & Scheduling:** Allocating egress link capacity across multiple priority queues using algorithms like **HTB (Hierarchical Token Bucket)**, **CBWFQ (Class-Based Weighted Fair Queuing)**, and **LLQ (Low-Latency Queuing)**.

### Why QoS Is Essential in Network Design

* **WAN Bottleneck Protection:** Branch offices routinely connect high-speed $1\text{ Gbps}$ LAN switches to lower-speed WAN circuits ($10\text{ Mbps}–200\text{ Mbps}$). QoS ensures congestion at the WAN edge never starves critical applications.
* **Protecting Real-Time Voice & Video:** Prevents bulk TCP flows (which naturally expand their congestion window until buffers fill—known as *bufferbloat*) from inducing latency spikes on UDP voice/video streams.
* **SLA Enforcement & Multi-Tenancy:** Allows service providers and enterprise core networks to guarantee contractual bandwidth tiers (`rate`) while allowing unused spare capacity to be borrowed (`ceil`) when the link is idle.

---

## 2. Lab Architecture: WAN Edge QoS Bottleneck & Hierarchical Shaping

In this tutorial, we will deploy a 4-node topology in **Containerlab** simulating a branch network (`Site A`) sending three distinct types of traffic across a **$10\text{ Mbps}$ WAN bottleneck** toward a data center (`Site B`):

1. **High-Priority Real-Time Traffic (VoIP / Telemetry — `UDP :5060`):** Marked with **EF (`DSCP 46`)**, guaranteed $3\text{ Mbps}$ with strict priority (`prio 1`).
2. **Mission-Critical Business App (`TCP :8080`):** Marked with **AF41 (`DSCP 34`)**, guaranteed $4\text{ Mbps}$ (`prio 2`), able to borrow up to $10\text{ Mbps}$ when idle.
3. **Bulk Best-Effort Transfer (`TCP :5201`):** Marked with **Default (`DSCP 0`)**, guaranteed $1\text{ Mbps}$ (`prio 3`), able to borrow up to $10\text{ Mbps}$ when idle—but immediately throttled down to its guaranteed share when higher-priority flows compete for bandwidth.

### Architectural Topology Diagram

```mermaid
graph LR
    subgraph LAN_A ["Branch LAN (10.1.0.0/24 - 1 Gbps)"]
        Client["<b>client-a</b><br/>Alpine + iperf3 + curl<br/>eth1: 10.1.0.10/24<br/>GW: 10.1.0.1<br/><i>Generates Voice, App & Bulk Flows</i>"]
    end

    subgraph Edge_Router ["Branch WAN Edge Router (QoS Enforcement)"]
        RouterA["<b>wan-edge</b><br/>Alpine + iptables + tc (HTB)<br/>eth1: 10.1.0.1/24 (LAN Ingress)<br/>eth2: 198.51.100.2/24 (WAN Egress)<br/><i>1. Marks DSCP via iptables<br/>2. Shapes eth2 egress to 10 Mbps</i>"]
    end

    subgraph WAN_ISP ["Simulated WAN Core Router"]
        ISP["<b>wan-core</b><br/>Alpine Linux Router<br/>eth1: 198.51.100.1/24<br/>eth2: 10.2.0.1/24"]
    end

    subgraph DC_B ["Data Center Server LAN (10.2.0.0/24)"]
        Server["<b>server-b</b><br/>Alpine + iperf3<br/>eth1: 10.2.0.10/24<br/>GW: 10.2.0.1<br/><i>UDP :5060 | TCP :8080 | TCP :5201</i>"]
    end

    Client <==>|"eth1 <---> eth1<br/>Uncongested LAN"| RouterA
    RouterA ==>|"eth2 ---> eth1<br/><b>HTB Shaped Egress: 10 Mbps</b><br/>Class 1:10 EF (3M) | Class 1:20 AF41 (4M) | Class 1:30 BE (1M)"| ISP
    ISP <==>|"eth2 <---> eth1<br/>Data Center Link"| Server

    style LAN_A fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style Edge_Router fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style WAN_ISP fill:#3f1d2e,stroke:#f43f5e,stroke-width:2px,color:#f8fafc
    style DC_B fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
```

> **Prerequisites Note:** Ensure the Linux kernel scheduler modules (`sch_htb`, `cls_u32`, `xt_DSCP`) are available on your Containerlab host (`sudo modprobe sch_htb cls_u32 xt_DSCP`). Most modern Linux distributions load these automatically when `tc` or `iptables` rules are applied.

---

## 3. End-to-End Packet Walkthrough (`client-a` $\rightarrow$ `server-b`)

Understanding how `wan-edge` classifies, marks, and schedules packets as they transition from a high-speed LAN (`eth1`) onto a constrained WAN circuit (`eth2`) illustrates how DiffServ prevents congestion starvation.

### QoS Classification, Marking & Scheduling Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant CA as client-a<br/>(10.1.0.10)
    participant IN as wan-edge Ingress<br/>(eth1 / iptables mangle)
    participant OUT as wan-edge Egress<br/>(eth2 / tc HTB Qdisc)
    participant WAN as wan-core<br/>(198.51.100.1 ↔ 10.2.0.1)
    participant SB as server-b<br/>(10.2.0.10)

    Note over CA: Simultaneous Flows Generated:<br/>1. Bulk TCP :5201 (Attempting 50+ Mbps)<br/>2. Critical App TCP :8080<br/>3. Real-Time VoIP UDP :5060 (2.5 Mbps)

    CA->>IN: 1. Packets arrive on eth1 (DSCP = 0x00)

    Note over IN: 2. Classification & DSCP Marking (PREROUTING)<br/>- UDP dport 5060 → Set DSCP EF (46 / 0xb8)<br/>- TCP dport 8080 → Set DSCP AF41 (34 / 0x88)<br/>- TCP dport 5201 → Keep DSCP CS0 (0 / 0x00)

    IN->>OUT: 3. Kernel routes Dst 10.2.0.0/24 via 198.51.100.1 → dev eth2

    Note over OUT: 4. HTB Egress Queuing & Scheduling (10 Mbps Ceiling)<br/>- u32 filters inspect IPv4 TOS/DSCP byte<br/>- Class 1:10 (EF, prio 1): Served FIRST (2.5 Mbps sent)<br/>- Class 1:20 (AF41, prio 2): Served SECOND (4+ Mbps sent)<br/>- Class 1:30 (BE, prio 3): Throttled to remaining ~2–3 Mbps<br/>(Excess Bulk packets buffered or dropped in Class 1:30 queue)

    OUT->>WAN: 5. Paced frames leave eth2 at <= 10 Mbps<br/>with preserved DSCP header markings

    WAN->>SB: 6. wan-core forwards packets to 10.2.0.10<br/>(DSCP bits remain visible on the wire)
```

### Step-by-Step Packet Evaluation & Scheduling

1. **`client-a` (Unmarked Traffic Generation):**
   * **Packet Headers:** `Src: 10.1.0.10` | `Dst: 10.2.0.10` | `IP ToS/DSCP: 0x00`
   * **How it's evaluated:** `client-a` transmits packets without trusting the endpoint to mark its own priority (a best-practice "zero-trust QoS" boundary design). All traffic is routed toward its default gateway `10.1.0.1` (`wan-edge`).

2. **`wan-edge` Ingress (`eth1` — `iptables` `mangle` Classification & Marking):**
   * **Headers Inspected:** Layer 4 Protocol (`UDP`/`TCP`) and Destination Port (`5060`, `8080`, `5201`).
   * **Action Taken:** Inside the `PREROUTING` chain of the `mangle` table, `wan-edge` inspects incoming packets and modifies the 6-bit **DSCP** field in the IPv4 header:
     * `UDP/5060` $\rightarrow$ stamped with `DSCP EF` (`46`, which shifts left by 2 ECN bits to `0xb8` in the IPv4 ToS byte).
     * `TCP/8080` $\rightarrow$ stamped with `DSCP AF41` (`34`, which equals `0x88` in the IPv4 ToS byte).
     * All other traffic $\rightarrow$ remains `DSCP 0` (`0x00`, Best Effort).

3. **`wan-edge` Egress (`eth2` — `tc` HTB Queuing & Bandwidth Arbitration):**
   * **Headers Inspected:** IPv4 ToS/DSCP byte (`0xb8`, `0x88`, `0x00`).
   * **How HTB Arbitrates Congestion:**
     * **Root Qdisc (`1:`):** Caps total physical egress on `eth2` to **`10mbit`**, preventing packets from piling up inside an unmanaged ISP modem buffer.
     * **Guaranteed Rate (`rate`) vs. Borrowed Ceiling (`ceil`):**
       * If **only** the Bulk transfer (`TCP/5201`) is active, Class `1:30` has `rate 1mbit ceil 10mbit`, so HTB lets it borrow all available tokens and reach $\approx 9.5 - 9.9\text{ Mbps}$ of throughput.
       * The moment Real-Time Voice (`Class 1:10`, `rate 3mbit`, `prio 1`) and the Business App (`Class 1:20`, `rate 4mbit`, `prio 2`) start transmitting, HTB's token bucket scheduler immediately stops lending spare tokens to `Class 1:30` (`prio 3`).
       * `Class 1:30` is clamped down toward its guaranteed floor (`1mbit` + any leftover capacity), queuing or dropping excess bulk TCP segments so TCP congestion control backs off—while `Class 1:10` experiences **$0\%$ packet loss** and sub-millisecond queuing delay.

4. **`wan-core` to `server-b` (End-to-End DiffServ Preservation):**
   * **Packet Headers:** `Src: 10.1.0.10` | `Dst: 10.2.0.10` | `TOS: 0xb8` / `0x88` / `0x00`
   * **How it's evaluated:** Because DSCP markings live inside the standard IPv4 header, `wan-core` and `server-b` can inspect the `tos` field directly via `tcpdump` without needing deep packet inspection. `wan-core` holds `10.2.0.1/24` on `eth2` (acting as `server-b`'s gateway) and routes return traffic (`10.1.0.0/24`) back via `198.51.100.2` (`wan-edge`).

---

## 4. Containerlab Topology & QoS Configuration

We can configure the entire network, static routes, DSCP marking rules (`iptables`), Hierarchical Token Bucket (`tc`) queues, and `iperf3` test servers inside a single Containerlab YAML file (`qos-lab.clab.yml`).

### Important: Containerlab Deployment & Kernel `tc` Notes

1. **Quote `tc` Commands Containing `: ` in YAML:** In YAML syntax, a colon followed by a space (`: `) denotes a key-value mapping. Commands such as `tc qdisc add dev eth2 root handle 1: htb default 30` or `parent 1: ` must be wrapped in quotes (`"..."`) so the YAML parser treats the entire command as a single string.
2. **Understanding IPv4 ToS Byte Bit-Shifting (`DSCP << 2`):** In an IPv4 header, the 8-bit ToS field consists of **6 bits of DSCP** followed by **2 bits of ECN** (Explicit Congestion Notification). When matching DSCP values with `tc filter ... u32 match ip tos <hex> 0xfc`, multiply the decimal DSCP value by 4 (`<< 2`) and mask with `0xfc` (`11111100` in binary) so ECN bits do not interfere with classification:
   * `EF` (`46`) $\times 4 = 184 \rightarrow$ **`0xb8`**
   * `AF41` (`34`) $\times 4 = 136 \rightarrow$ **`0x88`**
   * `BE` (`0`) $\times 4 = 0 \rightarrow$ **`0x00`**
3. **Symmetric Static Routing Across the Transit Link:** Because Containerlab attaches a management network (`eth0`) with a default gateway to every container, explicitly configure static routes for `10.1.0.0/24` and `10.2.0.0/24` on `wan-edge` and `wan-core` so inter-site traffic never leaks out `eth0`.
4. **Always Pass `--reconfigure` When Redeploying:** Run `sudo containerlab deploy -t qos-lab.clab.yml --reconfigure` so the node containers recreate cleanly without duplicate `tc` qdisc errors.

### Step 1: Create the Topology File (`qos-lab.clab.yml`)

Create a lab directory (`mkdir -p qos-lab && cd qos-lab`) and save the following configuration as `qos-lab.clab.yml`:

```yaml
name: qos-lab

topology:
  nodes:
    client-a:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iperf3 curl tcpdump iproute2
        - ip addr add 10.1.0.10/24 dev eth1
        - ip route replace default via 10.1.0.1 dev eth1

    wan-edge:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iptables iproute2 tcpdump

        # 1. Configure LAN (eth1), WAN (eth2), and route to Site B (10.2.0.0/24)
        - ip addr add 10.1.0.1/24 dev eth1
        - ip addr add 198.51.100.2/24 dev eth2
        - ip route replace 10.2.0.0/24 via 198.51.100.1 dev eth2
        - sysctl -w net.ipv4.ip_forward=1

        # 2. Classification & DSCP Marking on LAN Ingress (eth1)
        - iptables -t mangle -A PREROUTING -i eth1 -p udp --dport 5060 -j DSCP --set-dscp-class EF
        - iptables -t mangle -A PREROUTING -i eth1 -p tcp --dport 8080 -j DSCP --set-dscp-class AF41
        - iptables -t mangle -A PREROUTING -i eth1 -p tcp --dport 5201 -j DSCP --set-dscp-class BE

        # 3. Hierarchical Token Bucket (HTB) Shaping on WAN Egress (eth2 -> 10 Mbps Bottleneck)
        # Note: Commands containing ": " (e.g., handle 1:, parent 1:, parent 1:10) are quoted for valid YAML
        - "tc qdisc add dev eth2 root handle 1: htb default 30"
        - "tc class add dev eth2 parent 1: classid 1:1 htb rate 10mbit ceil 10mbit"

        # Class 1:10 - High-Priority Real-Time Voice/Telemetry (EF / DSCP 46 -> ToS 0xb8)
        - "tc class add dev eth2 parent 1:1 classid 1:10 htb rate 3mbit ceil 5mbit prio 1"
        - "tc qdisc add dev eth2 parent 1:10 handle 10: fq_codel"

        # Class 1:20 - Mission-Critical Business App (AF41 / DSCP 34 -> ToS 0x88)
        - "tc class add dev eth2 parent 1:1 classid 1:20 htb rate 4mbit ceil 10mbit prio 2"
        - "tc qdisc add dev eth2 parent 1:20 handle 20: fq_codel"

        # Class 1:30 - Default Best-Effort / Bulk Transfers (BE / DSCP 0 -> ToS 0x00)
        - "tc class add dev eth2 parent 1:1 classid 1:30 htb rate 1mbit ceil 10mbit prio 3"
        - "tc qdisc add dev eth2 parent 1:30 handle 30: fq_codel"

        # 4. Attach u32 DSCP Filters (masking upper 6 bits with 0xfc)
        - "tc filter add dev eth2 protocol ip parent 1:0 prio 1 u32 match ip tos 0xb8 0xfc flowid 1:10"
        - "tc filter add dev eth2 protocol ip parent 1:0 prio 2 u32 match ip tos 0x88 0xfc flowid 1:20"
        - "tc filter add dev eth2 protocol ip parent 1:0 prio 3 u32 match ip tos 0x00 0xfc flowid 1:30"

    wan-core:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache tcpdump iproute2
        - ip addr add 198.51.100.1/24 dev eth1
        - ip addr add 10.2.0.1/24 dev eth2
        - ip route replace 10.1.0.0/24 via 198.51.100.2 dev eth1
        - sysctl -w net.ipv4.ip_forward=1

    server-b:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iperf3 tcpdump iproute2
        - ip addr add 10.2.0.10/24 dev eth1
        - ip route replace default via 10.2.0.1 dev eth1

        # Start three iperf3 listeners representing distinct service tiers:
        # Port 5060: Real-Time VoIP/Telemetry | Port 8080: Critical App | Port 5201: Bulk Transfer
        - sh -c "iperf3 -s -p 5060 -D"
        - sh -c "iperf3 -s -p 8080 -D"
        - sh -c "iperf3 -s -p 5201 -D"

  links:
    - endpoints: ["client-a:eth1", "wan-edge:eth1"]
    - endpoints: ["wan-edge:eth2", "wan-core:eth1"]
    - endpoints: ["wan-core:eth2", "server-b:eth1"]
```

### Step 2: Deploy the Topology

```bash
sudo modprobe sch_htb cls_u32
sudo containerlab deploy -t qos-lab.clab.yml --reconfigure
```

---

## 5. Testing QoS Throttling & Priority Arbitration

In this section, we will run controlled experiments to verify:
1. End-to-end Layer 3 reachability across `wan-edge` and `wan-core`.
2. How `iptables` and `tc` are configured on `wan-edge`.
3. How **borrowing (`ceil`)** lets a low-priority bulk flow use the full $10\text{ Mbps}$ WAN link when the network is idle.
4. How **congestion arbitration (`rate` + `prio`)** immediately throttles that bulk flow when high-priority voice (`EF`) and critical application (`AF41`) traffic start competing for the link.

### 1. Verify End-to-End Connectivity (`ping`)

Confirm `client-a` (`10.1.0.10`) can reach `server-b` (`10.2.0.10`) with $0\%$ packet loss before running bandwidth tests:

```bash
docker exec -it clab-qos-lab-client-a ping -c 3 10.2.0.10
```

*Expected Output:*
```text
PING 10.2.0.10 (10.2.0.10): 56 data bytes
64 bytes from 10.2.0.10: seq=0 ttl=62 time=0.098 ms
64 bytes from 10.2.0.10: seq=1 ttl=62 time=0.090 ms
64 bytes from 10.2.0.10: seq=2 ttl=62 time=0.194 ms

--- 10.2.0.10 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
```

### 2. Inspect `iptables` DSCP Marking Rules and `tc` HTB Hierarchy

Verify the `mangle` table rules on `wan-edge`:

```bash
docker exec -it clab-qos-lab-wan-edge iptables -t mangle -L PREROUTING -v -n
```

*Expected Output:*
```text
Chain PREROUTING (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 DSCP       udp  --  eth1   *       0.0.0.0/0            0.0.0.0/0            udp dpt:5060 DSCP set 0x2e
    0     0 DSCP       tcp  --  eth1   *       0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 DSCP set 0x22
    0     0 DSCP       tcp  --  eth1   *       0.0.0.0/0            0.0.0.0/0            tcp dpt:5201 DSCP set 0x00
```
*(Note: Hex `0x2e` = decimal `46` (`EF`), and hex `0x22` = decimal `34` (`AF41`)).*

Next, inspect the HTB classes configured on `wan-edge`'s `eth2` interface:

```bash
docker exec -it clab-qos-lab-wan-edge tc -s class show dev eth2
```

### 3. Baseline Test: Uncongested Link (Bulk Traffic Borrowing Full 10 Mbps)

When no high-priority traffic is present, Class `1:30` (Best Effort, `rate 1mbit ceil 10mbit`) is allowed to borrow all unused bandwidth up to the $10\text{ Mbps}$ root ceiling.

Run a 10-second bulk TCP test on port `5201` from `client-a` to `server-b` (using `--forceflush` to print live per-second intervals):

```bash
docker exec -it clab-qos-lab-client-a iperf3 -c 10.2.0.10 -p 5201 -t 10 --forceflush
```

*Expected Output:*
```text
Connecting to host 10.2.0.10, port 5201
[  5] local 10.1.0.10 port 53606 connected to 10.2.0.10 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  1.88 MBytes  15.7 Mbits/sec   11   46.1 KBytes       
[  5]   1.00-2.00   sec   896 KBytes  7.34 Mbits/sec    7   36.9 KBytes       
...
[  5]   9.00-10.00  sec  1.12 MBytes  9.44 Mbits/sec    7   36.9 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  12.4 MBytes  10.4 Mbits/sec   65            sender
[  5]   0.00-10.00  sec  11.8 MBytes  9.86 Mbits/sec                  receiver
```

*Expected Observation:*
* Because the link is idle, the bulk download borrows the full $10\text{ Mbps}$ WAN link capacity ($\approx 9.5 - 9.9\text{ Mbits/sec}$ receiver throughput after an initial token-bucket burst in the first second).

### 4. Contention Test: Simultaneous Bulk + Critical App + Real-Time VoIP

Now let's simulate real-world WAN congestion by launching **all three traffic classes at the exact same time** for 15 seconds across the $10\text{ Mbps}$ bottleneck:

* **Flow A (Bulk Backup — `TCP :5201`, `BE`):** Tries to consume as much bandwidth as possible (`15s`).
* **Flow B (Critical App — `TCP :8080`, `AF41`):** Starts 3 seconds later (`12s`), guaranteed $4\text{ Mbps}$.
* **Flow C (VoIP Stream — `UDP :5060`, `EF`):** Starts 5 seconds later (`10s`) at a constant $2.5\text{ Mbps}$ UDP stream (`-u -b 2.5M`), guaranteed $3\text{ Mbps}$ at highest priority (`prio 1`).

Run the combined contention test from `client-a`:

```bash
docker exec -it clab-qos-lab-client-a sh -c '
  echo "=== Starting Bulk Transfer (TCP :5201 - Best Effort) ==="
  iperf3 -c 10.2.0.10 -p 5201 -t 15 > /tmp/bulk.log &
  sleep 3

  echo "=== Starting Critical App (TCP :8080 - AF41) ==="
  iperf3 -c 10.2.0.10 -p 8080 -t 12 > /tmp/app.log &
  sleep 2

  echo "=== Starting Real-Time VoIP (UDP :5060 - EF @ 2.5 Mbps) ==="
  iperf3 -c 10.2.0.10 -p 5060 -u -b 2.5M -t 10 > /tmp/voip.log &

  wait
  echo "--- 1. REAL-TIME VOIP (EF - Port 5060) ---" && tail -n 5 /tmp/voip.log
  echo "--- 2. CRITICAL APP (AF41 - Port 8080) ---" && tail -n 4 /tmp/app.log
  echo "--- 3. BULK TRANSFER (BE - Port 5201) ---" && tail -n 4 /tmp/bulk.log
'
```

*Expected Output Summary:*
* **Real-Time VoIP (`UDP :5060` — `EF`):** Achieves the full $2.50\text{ Mbits/sec}$ with **$0\%$ packet loss** and minimal jitter ($< 2\text{ ms}$), completely unaffected by the competing TCP streams.
* **Critical App (`TCP :8080` — `AF41`):** Receives its guaranteed $4.0 - 4.8\text{ Mbits/sec}$ share.
* **Bulk Transfer (`TCP :5201` — `BE`):** Starts near $9.8\text{ Mbps}$ during the first 3 seconds, then is **immediately throttled down to $\approx 1.8 - 2.5\text{ Mbits/sec}$** once `AF41` and `EF` enter the link!

---

## 6. Observing QoS Marking & Queue Drops on the Network

You can verify both the **IPv4 DSCP header markings** on the wire and the **live HTB queue counters** on `wan-edge` while traffic is flowing.

### 1. Inspect Real-Time HTB Queue Statistics & Drops (`wan-edge`)

Run `tc -s class show dev eth2` on `wan-edge` during or immediately after the contention test:

```bash
docker exec -it clab-qos-lab-wan-edge tc -s class show dev eth2
```

*Example Output Snippet:*
```text
class htb 1:10 parent 1:1 leaf 10: prio 1 rate 3Mbit ceil 5Mbit burst 1600b cburst 1600b
 Sent 3214500 bytes 2250 pkt (dropped 0, overlimits 0 requeues 0)
 backlog 0b 0p requeues 0
 lended: 2250 borrowed: 0 giants: 0

class htb 1:20 parent 1:1 leaf 20: prio 2 rate 4Mbit ceil 10Mbit burst 1600b cburst 1600b
 Sent 6842100 bytes 4520 pkt (dropped 2, overlimits 1420 requeues 0)
 backlog 0b 0p requeues 0
 lended: 4100 borrowed: 420 giants: 0

class htb 1:30 parent 1:1 leaf 30: prio 3 rate 1Mbit ceil 10Mbit burst 1600b cburst 1600b
 Sent 5120400 bytes 3390 pkt (dropped 184, overlimits 4910 requeues 0)
 backlog 0b 0p requeues 0
 lended: 1850 borrowed: 1540 giants: 0
```

*What to observe:*
* **Zero Drops in Priority Class (`1:10`):** Notice `dropped 0` and `overlimits 0` in `class htb 1:10` (`EF`). Every single VoIP packet was transmitted immediately.
* **Targeted Throttling in Best-Effort Class (`1:30`):** Notice `overlimits 4910` and `dropped 184` inside `class htb 1:30` (`BE`). Instead of blindly tail-dropping packets from all applications, HTB confined packet buffering and drops exclusively to the low-priority bulk queue.

### 2. Capture DSCP Markings on the WAN Link (`wan-core`)

Run `tcpdump` with `-v` on `wan-core` (`eth1`) to inspect the IPv4 `tos` field stamped by `wan-edge`:

```bash
docker exec -it clab-qos-lab-wan-core tcpdump -i eth1 -nn -v -c 10 ip
```

While `tcpdump` is listening, send a quick test burst from `client-a` on port `5060` (`EF`):

```bash
docker exec -it clab-qos-lab-client-a iperf3 -c 10.2.0.10 -p 5060 -u -b 1M -t 2
```

*Example Output on `wan-core`:*
```text
14:22:10.412890 IP (tos 0xb8, ttl 63, id 41201, offset 0, flags [DF], proto UDP (17), length 1476)
    10.1.0.10.49152 > 10.2.0.10.5060: UDP, length 1448
```

*What to observe:*
* **`tos 0xb8` on the Wire:** Even though `client-a` transmitted standard unmarked UDP packets (`tos 0x0`), `wan-edge` stamped **`tos 0xb8`** (`DSCP 46` / `EF`) into the IPv4 header before forwarding it onto the WAN, allowing every downstream router in the carrier network to honor its priority.

---

## 7. Clean Up

Destroy the lab and remove all virtual interfaces when finished:

```bash
sudo containerlab destroy -t qos-lab.clab.yml --cleanup
```
