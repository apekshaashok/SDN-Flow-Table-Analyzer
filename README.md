# Multi-Switch Flow Table Analyzer
### SDN Project — Computer Networks UE24CS252B | PES University

---

## Problem Statement

In traditional networks, packet forwarding logic is hardcoded into each switch independently. There is no central visibility — you cannot easily see which rules are being used, which are stale, or how traffic patterns are affecting the network.

This project uses **Software Defined Networking (SDN)** with a **Ryu controller** and **OpenFlow 1.3** to build a system that:

- Dynamically installs forwarding rules across **3 switches simultaneously**
- Retrieves and displays flow table entries from every switch every 10 seconds
- Classifies each rule as **ACTIVE** (matched traffic) or **UNUSED** (no traffic yet)
- Updates the report in real time as traffic patterns change

---

## Architecture

```
                    ┌──────────────────────────┐
                    │   Ryu SDN Controller      │
                    │  flow_analyzer_controller │
                    │  ─ L2 learning switch     │
                    │  ─ FlowStats poller       │
                    │  ─ ACTIVE/UNUSED report   │
                    └────┬──────────┬───────┬───┘
                 OF1.3   │          │       │  OF1.3
              TCP:6633   │          │       │
           ┌─────────────┘    ┌─────┘    └──────────┐
           ▼                  ▼                      ▼
      ┌─────────┐        ┌─────────┐          ┌─────────┐
      │ Switch  │◄──────►│ Switch  │◄─────────►│ Switch  │
      │   S1    │        │   S2    │           │   S3    │
      └──┬───┬──┘        └──┬───┬──┘          └──┬───┬──┘
         │   │              │   │                 │   │
        H1   H2            H3   H4               H5   H6
    10.0.0.1  .2       10.0.0.3  .4          10.0.0.5  .6

Port map:
  S1: port1=H1, port2=H2, port3 → S2
  S2: port1=H3, port2=H4, port3 → S1, port4 → S3
  S3: port1=H5, port2=H6, port3 → S2
```

**Control plane:** Ryu ↔ switches via OpenFlow 1.3 over TCP:6633  
**Data plane:** S1 – S2 – S3 linear chain + host links  
**Stats polling:** Controller requests FlowStatsReply from every switch every 10 s

---

## File Structure

```
sdn_project/
├── flow_analyzer_controller.py   # Ryu controller (ALL logic here)
├── multi_switch_topo.py          # Mininet topology script
└── README.md
```

---

## Setup & Installation

```bash
# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Install Mininet and Open vSwitch
sudo apt install mininet openvswitch-switch python3-pip -y

# 3. Install Ryu
pip install ryu --break-system-packages

# 4. Verify Mininet works
sudo mn --test pingall
sudo mn -c          # clean up after test
```

---

## Execution Steps

You need **two terminals open simultaneously**.

### Terminal 1 — Start Ryu Controller

```bash
ryu-manager flow_analyzer_controller.py --verbose
```

Wait for this output before starting Terminal 2:
```
============================================================
  Flow Table Analyzer — Controller started
  Poll interval : 10s
  Idle timeout  : 30s
  Hard timeout  : 120s
============================================================
```

### Terminal 2 — Start Mininet Topology

```bash
sudo python3 multi_switch_topo.py
```

The script will:
1. Verify the controller is reachable (port 6633)
2. Build the 3-switch topology
3. Run `pingall` automatically
4. Drop you into the `mininet>` CLI

---

## Test Scenarios

### Scenario 1: Active Traffic — ping

```bash
# In mininet> CLI:
h1 ping -c 10 h6        # Cross-switch: H1 → S1 → S2 → S3 → H6
h3 ping -c 5 h4         # Same-switch:  H3 → S2 → H4
pingall                 # All 6 hosts ping each other
```

**What to observe in Terminal 1 (after ~10 seconds):**

```
════════════════════════════════════════════════════════════════════════
  FLOW TABLE REPORT   14:22:05
════════════════════════════════════════════════════════════════════════

  ┌─ Switch S1  (dpid=1)
  │  PRI  MATCH                                   PKTS     BYTES  AGE(s)  STATUS
  │  ────────────────────────────────────────────────────────────────────
  │     1  port=1, src=:00:01, dst=:00:06           10       980      12  ACTIVE  ✓
  │        action: → port 3
  │     1  port=3, src=:00:06, dst=:00:01           10       980      12  ACTIVE  ✓
  │        action: → port 1
  │     0  <table-miss (match-all)>                  2       196      45  UNUSED  ✗
  │        action: → CONTROLLER
  └─ 3 entries on S1
```

Rules for active pings show **ACTIVE ✓**. The table-miss rule on switches not in the traffic path shows **UNUSED ✗**.

### Scenario 2: No Traffic → Unused Rules

After pings finish, wait 10 seconds without sending any traffic:

```bash
# Do nothing for 10 seconds, then observe the report
```

**Expected:** All forwarding rules (priority=1) show **UNUSED ✗** because `packet_count` = 0 for this snapshot (or the rules have timed out and been removed by OVS after `idle_timeout=30s`).

Switches not involved in the last traffic session (e.g. S3 when only h1↔h2 communicated) show:
```
  ┌─ Switch S3  (dpid=3)
  │     0  <table-miss (match-all)>                  0         0       8  UNUSED  ✗
  │        action: → CONTROLLER
  └─ 1 entries on S3
```

### Scenario 3: Throughput with iperf

```bash
# In mininet> CLI:
h1 iperf -s &               # Start iperf server on h1 (background)
h6 iperf -c 10.0.0.1        # Run iperf client: h6 → h1 (10 seconds)
```

After iperf finishes, the flow report shows very high **Bytes** counts on the active rules, confirming bulk data bypassed the controller entirely after the first packet.

### Scenario 4: Inspect raw OVS flow tables

```bash
# In mininet> CLI:
sh ovs-ofctl dump-flows s1 -O OpenFlow13
sh ovs-ofctl dump-flows s2 -O OpenFlow13
sh ovs-ofctl dump-flows s3 -O OpenFlow13
```

This shows the exact same information Ryu reads via FlowStatsRequest.

---

## Expected Output

### Controller terminal during pingall:

```
[+] Switch connected  dpid=1
    [S1] Table-miss rule installed (priority=0)
[+] Switch connected  dpid=2
    [S2] Table-miss rule installed (priority=0)
[+] Switch connected  dpid=3
    [S3] Table-miss rule installed (priority=0)
    [S1] FLOOD    00:00:00:00:00:01 → ff:ff:ff:ff:ff:ff  in=1 (dst unknown)
    [S1] LEARN    00:00:00:00:00:01 → port 1
    [S1] UNICAST  00:00:00:00:00:06 → 00:00:00:00:00:01  in=3 out=1
    [S1] FLOW_MOD  priority=1  in=3 src=:00:06 dst=:00:01 → out=1  idle=30s
```

### Periodic report (every 10 seconds):

```
════════════════════════════════════════════════════════════════════════
  FLOW TABLE REPORT   14:25:10
════════════════════════════════════════════════════════════════════════

  ┌─ Switch S1  (dpid=1)
  │  PRI  MATCH                                   PKTS     BYTES  AGE(s)  STATUS
  │  ──────────────────────────────────────────────────────────────────
  │     1  port=1, src=:00:01, dst=:00:06           20      1960      22  ACTIVE  ✓
  │        action: → port 3
  │     1  port=3, src=:00:06, dst=:00:01           19      1862      22  ACTIVE  ✓
  │        action: → port 1
  │     0  <table-miss (match-all)>                  4       392      32  UNUSED  ✗
  │        action: → CONTROLLER
  └─ 3 entries on S1

  ┌─ Switch S2  (dpid=2)
  │     1  port=3, src=:00:01, dst=:00:06           20      1960      22  ACTIVE  ✓
  │        action: → port 4
  │     ...
  └─ 5 entries on S2

  ┌─ Switch S3  (dpid=3)
  │     1  port=3, src=:00:01, dst=:00:06           20      1960      22  ACTIVE  ✓
  │        action: → port 2
  │     ...
  └─ 3 entries on S3

──────────────────────────────────────────────────────────────────────
  SUMMARY  |  ACTIVE: 6   UNUSED: 3   TOTAL: 9
════════════════════════════════════════════════════════════════════════
```

---

## Performance Observation

### Latency (ping RTT)

```bash
mininet> h1 ping -c 20 h6
```

- **Packets 1–2:** Higher RTT (~8–15ms) — first packet hits controller via packet_in
- **Packets 3–20:** Low RTT (~1–3ms) — flow rule installed, switch forwards directly

### Throughput (iperf)

```bash
mininet> h1 iperf -s &
mininet> h6 iperf -c 10.0.0.1 -t 10
```

Typical results on VM:
- Without `--bw` cap: 400–950 Mbps (limited by VM CPU/memory)
- With `--bw 10`: capped at ~10 Mbps with visible flow stats showing bulk bytes

---

## Proof of Execution (Screenshots to capture)

1. `ryu-manager` terminal: switch connections + packet_in events
2. Mininet `pingall` output: 0% dropped
3. Flow Table Report: ACTIVE vs UNUSED classification with packet counts
4. `ovs-ofctl dump-flows s1/s2/s3` output matching controller report
5. iperf throughput results
6. Report after traffic stops (all rules become UNUSED)

---

## References

1. Ryu SDN Framework — https://ryu.readthedocs.io/en/latest/
2. OpenFlow 1.3 Specification — https://opennetworking.org/wp-content/uploads/2014/10/openflow-spec-v1.3.0.pdf
3. Mininet Walkthrough — https://mininet.org/walkthrough/
4. Open vSwitch Documentation — https://www.openvswitch.org/
5. Ryu OF1.3 Parser API — https://ryu.readthedocs.io/en/latest/ofproto_v1_3_ref.html
6. Mininet Python API — http://mininet.org/api/
