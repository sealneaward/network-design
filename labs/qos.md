# Lab Assignment: Enterprise WAN Edge QoS & Hierarchical Traffic Shaping in Containerlab

## Overview & Objectives

The objective of this lab is to design, deploy, and verify an enterprise **Differentiated Services (DiffServ) Quality of Service (QoS)** architecture using **Containerlab**. When high-speed branch LANs (`10.10.0.0/24` and `10.20.0.0/24`) converge onto a bandwidth-constrained WAN circuit (`12 Mbps`), unshaped First-In, First-Out (FIFO) queuing allows bulk backups and large downloads to starve latency-sensitive voice and mission-critical business applications.

Your primary task is to configure a **Branch WAN Edge Router (`wan-edge`)** to perform **zero-trust ingress classification and DSCP marking** using `iptables` (`mangle` table) and **egress Hierarchical Token Bucket (HTB) traffic shaping** with `fq_codel` leaf queues using Linux Traffic Control (`tc`), ensuring strict priority arbitration across four distinct service tiers (`EF`, `AF41`, `AF21`, and `BE`).

---

## 1. Network Topology & IP Allocation

Use the diagram below to configure your Containerlab node interfaces, IP addressing, static routing, and QoS service tiers across the Branch LANs (`10.10.0.0/24`, `10.20.0.0/24`), WAN Transit (`198.51.100.0/24`), and Data Center LAN (`10.99.0.0/24`).

```mermaid
graph TD
    subgraph Voice_LAN ["Voice & Telemetry LAN (10.10.0.0/24)"]
        VoiceHost["<b>voice-host</b><br/>Alpine + iperf3<br/>eth1: 10.10.0.10/24<br/>GW: 10.10.0.1<br/><i>VoIP Stream: UDP :5060</i>"]
    end

    subgraph Data_LAN ["Corporate & Bulk LAN (10.20.0.0/24)"]
        AppHost["<b>app-host</b><br/>Alpine + iperf3 + curl<br/>eth1: 10.20.0.10/24<br/>GW: 10.20.0.1<br/><i>ERP App: TCP :8443 | Bulk: TCP :5201</i>"]
    end

    subgraph Edge_Router ["Branch WAN Edge Router (QoS Enforcement)"]
        WanEdge["<b>wan-edge</b><br/>Alpine + iptables + tc (HTB)<br/>eth1: 10.10.0.1/24 (Voice LAN)<br/>eth2: 10.20.0.1/24 (Data LAN)<br/>eth3: 198.51.100.2/24 (WAN Bottleneck)<br/><i>1. Ingress DSCP Marking (eth1/eth2)<br/>2. Egress HTB Shaping: 12 Mbps (eth3)</i>"]
    end

    subgraph WAN_Transit ["Carrier WAN Core Router"]
        WanCore["<b>wan-core</b><br/>Alpine Linux Router<br/>eth1: 198.51.100.1/24<br/>eth2: 10.99.0.1/24<br/><i>Preserves End-to-End DSCP</i>"]
    end

    subgraph DC_LAN ["Data Center Server LAN (10.99.0.0/24)"]
        DCServer["<b>dc-server</b><br/>Alpine + iperf3 + python3<br/>eth1: 10.99.0.100/24<br/>GW: 10.99.0.1<br/><i>UDP :5060 | TCP :8443 | TCP :5201 | HTTP :8080</i>"]
    end

    VoiceHost <==>|"eth1 <---> eth1<br/>Uncongested LAN"| WanEdge
    AppHost <==>|"eth1 <---> eth2<br/>Uncongested LAN"| WanEdge
    WanEdge ==>|"eth3 ---> eth1<br/><b>HTB Shaped Egress: 12 Mbps</b><br/>1:10 EF (3M) | 1:20 AF41 (4M) | 1:30 AF21 (2M) | 1:40 BE (1M)"| WanCore
    WanCore <==>|"eth2 <---> eth1<br/>Data Center Link"| DCServer

    style Voice_LAN fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style Data_LAN fill:#1e293b,stroke:#fbbf24,stroke-width:2px,color:#f8fafc
    style Edge_Router fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style WAN_Transit fill:#3f1d2e,stroke:#f43f5e,stroke-width:2px,color:#f8fafc
    style DC_LAN fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
```

> **Host Prerequisite:** Ensure the Linux kernel QoS scheduler and classification modules (`sch_htb`, `sch_fq_codel`, `cls_u32`, `xt_DSCP`) are available on your Containerlab host machine prior to deployment (`sudo modprobe sch_htb sch_fq_codel cls_u32 xt_DSCP`).

---

## 2. Repository Directory Structure

Ensure your local repository matches the following structure before submitting:

```text
README.md
lab.clab.yml
```

---

## 3. Important: YAML Syntax, DSCP Bit-Shifting, and Containerlab Redeployment

Misconfigured `tc` filters or unquoted colons in `lab.clab.yml` are the most common causes of deployment failures and misclassified traffic. Follow these rules carefully:

1. **Quote `tc` Commands Containing `: ` in YAML:** In YAML syntax, a colon followed by a space (`: `) is parsed as a key-value mapping. Commands such as `tc qdisc add dev eth3 root handle 1: htb default 40` or `parent 1:10 ` **must** be wrapped in double quotes (`"..."`) so YAML treats the entire command as a string.
2. **Calculate IPv4 ToS Hex Values Accurately (`DSCP << 2`):** In the IPv4 header, the 8-bit ToS byte stores the **6-bit DSCP value** in the upper 6 bits and **2 ECN bits** in the lower 2 bits. When matching DSCP markings in `tc filter ... u32 match ip tos <hex> 0xfc`, shift the decimal DSCP value left by 2 bits ($\text{DSCP} \times 4$) and apply the `0xfc` mask:
   * **EF (`DSCP 46`):** $46 \times 4 = 184 \rightarrow$ **`0xb8`** (Strict Real-Time Voice: `UDP :5060`)
   * **AF41 (`DSCP 34`):** $34 \times 4 = 136 \rightarrow$ **`0x88`** (Mission-Critical ERP App: `TCP :8443`)
   * **AF21 (`DSCP 18`):** $18 \times 4 = 72 \rightarrow$ **`0x48`** (Transactional Web API: `TCP :8080`)
   * **BE / CS0 (`DSCP 0`):** $0 \times 4 = 0 \rightarrow$ **`0x00`** (Default Bulk Transfer: `TCP :5201`)
3. **Symmetric Static Routing Without `eth0` Leaks:** Containerlab attaches a Docker management interface (`eth0`) with a default gateway to every container. Explicitly configure static routes for `10.99.0.0/24` on `wan-edge` and for `10.10.0.0/24` and `10.20.0.0/24` on `wan-core` so test traffic always traverses the shaped `eth3` WAN circuit.
4. **Always Use `--reconfigure` When Updating QoS Rules:** Adding duplicate `tc` qdiscs or `iptables` rules on a running container will fail or skew packet counters. Always redeploy with `sudo containerlab deploy -t lab.clab.yml --reconfigure`.

---

## 4. Configuration & Topology Skeleton

### A. Containerlab Skeleton Topology (`lab.clab.yml`)

Complete the skeleton YAML below by configuring:
1. **End Hosts (`voice-host` & `app-host`):** LAN interface IP addresses (`10.10.0.10/24` and `10.20.0.10/24`) and default routes pointing to `wan-edge`.
2. **WAN Edge Router (`wan-edge`):**
   * IP addressing on `eth1` (`10.10.0.1/24`), `eth2` (`10.20.0.1/24`), `eth3` (`198.51.100.2/24`), static route to `10.99.0.0/24` via `198.51.100.1`, and IPv4 forwarding.
   * `iptables` (`mangle` table `PREROUTING`) ingress rules on `eth1` and `eth2` marking `UDP :5060` as `EF`, `TCP :8443` as `AF41`, `TCP :8080` as `AF21`, and `TCP :5201` as `BE`.
   * Egress HTB shaping on `eth3` with a **$12\text{ Mbps}$** root ceiling (`classid 1:1`) and four child classes (`fq_codel` leaf qdiscs) matched via `u32` `ip tos` filters:
     * `Class 1:10` (`EF` / `0xb8`): `rate 3mbit ceil 5mbit prio 1`
     * `Class 1:20` (`AF41` / `0x88`): `rate 4mbit ceil 12mbit prio 2`
     * `Class 1:30` (`AF21` / `0x48`): `rate 2mbit ceil 12mbit prio 3`
     * `Class 1:40` (`BE` / `0x00`, default): `rate 1mbit ceil 12mbit prio 4`
3. **Carrier WAN Core (`wan-core`):** IP addressing on `eth1` (`198.51.100.1/24`) and `eth2` (`10.99.0.1/24`), static routes back to `10.10.0.0/24` and `10.20.0.0/24` via `198.51.100.2`, and IPv4 forwarding.
4. **Data Center Server (`dc-server`):** Interface `eth1` (`10.99.0.100/24`), default route via `10.99.0.1`, background `iperf3` servers on ports `5060`, `8443`, and `5201`, and a Python HTTP server on port `8080` serving `/tmp/erp.json` containing `{"dc":"dc-server","qos":"verified"}`.

```yaml
name: wan-qos-lab

topology:
  nodes:
    voice-host:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iperf3 tcpdump iproute2
        # TODO: Configure eth1 (10.10.0.10/24) and default route via 10.10.0.1

    app-host:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iperf3 curl tcpdump iproute2
        # TODO: Configure eth1 (10.20.0.10/24) and default route via 10.20.0.1

    wan-edge:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iptables iproute2 tcpdump
        # TODO: Configure eth1 (10.10.0.1/24), eth2 (10.20.0.1/24), eth3 (198.51.100.2/24), static route to 10.99.0.0/24 via 198.51.100.1, and IPv4 forwarding
        # TODO: Add iptables mangle PREROUTING rules on eth1/eth2 to mark:
        #       - UDP dport 5060 -> DSCP EF
        #       - TCP dport 8443 -> DSCP AF41
        #       - TCP dport 8080 -> DSCP AF21
        #       - TCP dport 5201 -> DSCP BE
        # TODO: Configure root HTB qdisc (default 40) and parent class 1:1 (rate 12mbit ceil 12mbit) on eth3
        # TODO: Create child HTB classes (1:10, 1:20, 1:30, 1:40) with fq_codel leaf qdiscs and u32 TOS filters (0xb8, 0x88, 0x48, 0x00)

    wan-core:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache tcpdump iproute2
        # TODO: Configure eth1 (198.51.100.1/24), eth2 (10.99.0.1/24), static routes to 10.10.0.0/24 and 10.20.0.0/24 via 198.51.100.2, and IPv4 forwarding

    dc-server:
      kind: linux
      image: alpine:latest
      exec:
        - apk add --no-cache iperf3 python3 tcpdump iproute2
        # TODO: Configure eth1 (10.99.0.100/24) and default route via 10.99.0.1
        # TODO: Start background iperf3 listeners on ports 5060, 8443, and 5201
        - sh -c 'echo '''{"dc":"dc-server","qos":"verified"}''' > /tmp/erp.json && nohup python3 -m http.server 8080 --bind 0.0.0.0 -d /tmp >/tmp/http.log 2>&1 &'

  links:
    - endpoints: ["voice-host:eth1", "wan-edge:eth1"]
    - endpoints: ["app-host:eth1", "wan-edge:eth2"]
    - endpoints: ["wan-edge:eth3", "wan-core:eth1"]
    - endpoints: ["wan-core:eth2", "dc-server:eth1"]
```

---

## 5. Lab Validation & Testing Log

Deploy your topology with `--reconfigure` (`sudo containerlab deploy -t lab.clab.yml --reconfigure`), then execute the following 5 evaluation commands against your running containers and verify that your output matches the expected results.

### Test 1: DiffServ Marking & HTB Class Verification (`wan-edge`)
Verify that `wan-edge` has active `iptables` DSCP marking rules in the `mangle` `PREROUTING` chain and a complete 4-class HTB hierarchy (`1:10`, `1:20`, `1:30`, `1:40`) capped at `12Mbit` on `eth3`.

```bash
docker exec -it clab-wan-qos-lab-wan-edge sh -c "iptables -t mangle -L PREROUTING -v -n && tc class show dev eth3 && tc filter show dev eth3"
```
* **Expected Output:** Displays `DSCP set 0x2e` (`EF`), `0x22` (`AF41`), `0x12` (`AF21`), and `0x00` (`BE`) rules in `iptables`, parent class `1:1` set to `rate 12Mbit ceil 12Mbit`, four child classes (`1:10`–`1:40`), and `u32` filters matching `0xb8/0xfc`, `0x88/0xfc`, `0x48/0xfc`, and `0x00/0xfc`.

### Test 2: Uncongested Bandwidth Borrowing (`app-host` Bulk Transfer)
Verify that when no higher-priority flows are competing on the WAN link, the Best-Effort class (`1:40`, `rate 1mbit ceil 12mbit`) borrows unused capacity up to the $12\text{ Mbps}$ WAN ceiling.

```bash
docker exec -it clab-wan-qos-lab-app-host iperf3 -c 10.99.0.100 -p 5201 -t 8
```
* **Expected Output:** Receiver throughput achieves approximately `11.0 - 11.8 Mbits/sec` across the 8-second test interval.

### Test 3: Multi-Class Congestion Arbitration (`voice-host` + `app-host` Simultaneous Load)
Verify that under heavy WAN congestion—when Bulk (`TCP :5201`), Critical ERP (`TCP :8443`), and Real-Time VoIP (`UDP :5060` at `2.5 Mbps`) run simultaneously—HTB protects VoIP with $0\%$ packet loss and enforces guaranteed bandwidth tiers while throttling Best-Effort traffic.

```bash
docker exec -d clab-wan-qos-lab-app-host sh -c "iperf3 -c 10.99.0.100 -p 5201 -t 14 > /tmp/bulk.log" && \
sleep 2 && \
docker exec -d clab-wan-qos-lab-app-host sh -c "iperf3 -c 10.99.0.100 -p 8443 -t 12 > /tmp/erp.log" && \
sleep 2 && \
docker exec -it clab-wan-qos-lab-voice-host iperf3 -c 10.99.0.100 -p 5060 -u -b 2.5M -t 10 && \
sleep 3 && \
docker exec -it clab-wan-qos-lab-app-host sh -c "echo '=== ERP (AF41) ===' && tail -n 4 /tmp/erp.log && echo '=== BULK (BE) ===' && tail -n 4 /tmp/bulk.log"
```
* **Expected Output:**
  * **VoIP (`UDP :5060` / `EF`):** Delivers `2.50 Mbits/sec` with **`0%` packet loss** and low jitter ($< 3\text{ ms}$).
  * **Critical ERP (`TCP :8443` / `AF41`):** Achieves at least its guaranteed `4.0+ Mbits/sec` throughput.
  * **Bulk Transfer (`TCP :5201` / `BE`):** Throttled down from $\sim 11.5\text{ Mbps}$ to approximately `2.0 - 4.0 Mbits/sec` during contention.

### Test 4: Wire-Level DSCP Preservation & Transactional HTTP (`app-host` to `dc-server`)
Verify that `wan-edge` stamps `tos 0x48` (`AF21`) onto transactional HTTP API requests (`TCP :8080`) and preserves that marking across `wan-core` while `dc-server` returns the expected JSON payload.

```bash
docker exec -d clab-wan-qos-lab-wan-core sh -c "tcpdump -i eth1 -nn -v -c 6 'tcp port 8080' > /tmp/dscp_capture.txt 2>&1" && \
sleep 1 && \
docker exec -it clab-wan-qos-lab-app-host curl -s http://10.99.0.100:8080/erp.json && \
sleep 1 && \
docker exec -it clab-wan-qos-lab-wan-core cat /tmp/dscp_capture.txt
```
* **Expected Output:** `curl` outputs `{"dc":"dc-server","qos":"verified"}`, and the `tcpdump` capture on `wan-core` shows `tos 0x48` on packets from `10.20.0.10` to `10.99.0.100.8080`.

### Test 5: Queue Isolation & Zero-Drop Priority Verification (`tc -s class show`)
Verify that HTB confined congestion drops and `overlimits` events strictly to lower-priority queues (`1:30` / `1:40`) while maintaining `dropped 0` in the Expedited Forwarding class (`1:10`).

```bash
docker exec -it clab-wan-qos-lab-wan-edge tc -s class show dev eth3
```
* **Expected Output:** `class htb 1:10` (`EF`) reports non-zero `Sent` bytes with **`dropped 0`**, whereas `class htb 1:40` (`BE`) shows non-zero `overlimits` and `dropped` packet counters resulting from congestion throttling.

---

## 6. Marking Rubric

This lab is graded out of a total of **100 points**. Work is evaluated based on repository completeness, topology configuration, and command-line validation outcomes.

| Category | Requirement / Description | Weight | Points |
| :--- | :--- | :---: | :---: |
| **Repository & Topology Setup** | • Clean repository structure containing `README.md` and a valid `lab.clab.yml`.<br>• Proper IP addressing, symmetric static routes, and IPv4 forwarding across `voice-host`, `app-host`, `wan-edge`, `wan-core`, and `dc-server`. | **20%** | **20 pts** |
| **Test Outcome 1: DSCP Marking & HTB Hierarchy** | • `wan-edge` accurately marks `EF`, `AF41`, `AF21`, and `BE` traffic in `iptables` (`mangle`) and enforces a 4-class `12 Mbps` HTB tree with `fq_codel` leaves and `u32` filters on `eth3`. | **20%** | **20 pts** |
| **Test Outcome 2: Uncongested Bandwidth Borrowing** | • Best-Effort traffic (`TCP :5201`) borrows spare capacity up to the `12 Mbps` WAN ceiling ($\approx 11.0 - 11.8\text{ Mbps}$) when the link is idle. | **20%** | **20 pts** |
| **Test Outcome 3 & 5: Congestion Arbitration & Queue Isolation** | • Under simultaneous multi-class load, `EF` VoIP (`UDP :5060`) achieves `2.5 Mbps` with `0%` loss (`dropped 0` in `class 1:10`), `AF41` ERP receives $\ge 4\text{ Mbps}$, and `BE` bulk traffic is throttled into `class 1:40` drops/overlimits. | **25%** | **25 pts** |
| **Test Outcome 4: End-to-End DSCP Preservation** | • `app-host` successfully retrieves `http://10.99.0.100:8080/erp.json` while `tcpdump` on `wan-core` confirms `tos 0x48` (`AF21`) is preserved across the WAN transit link. | **15%** | **15 pts** |
| **Total** | | **100%** | **100 pts** |
