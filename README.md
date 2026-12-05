# Automotive-CAN-Bus-Security-Lab
Hands-on Controller Area Network (CAN) bus sniffing, packet injection spoofing, Wireshark dissection, and ISO/SAE 21434 &amp; AIS 189 TARA risk analysis using Linux vcan and ICSim.

---

## Tools & Environment
* **OS & Kernel:** Kali Linux 2026 (`vcan` virtual CAN kernel module)
* **CAN Utilities:** `can-utils` (`candump`, `cansend`, `canplayer`)
* **Simulator:** OpenGarages Instrument Cluster Simulator (`ICSim`)
* **Packet Analysis:** Wireshark (Controller Area Network dissector)

---

## Lab Execution & Findings

### 1. Virtual CAN Bus (`vcan0`) & `ICSim` Testbed Setup
Initialized virtual CAN interface `vcan0` and launched the simulated ECU controller and instrument cluster dashboard.

![Virtual CAN Bus Testbed Setup](1_vcan0_icsim_testbed_setup.png)

### 2. Live CAN Bus Traffic Sniffing (`candump`)
Captured unencrypted broadcast CAN frames (`0x309`, `0x183`, `0x244`, `0x188`, `0x19B`) in real time using `candump vcan0`.

![Live CAN Bus Traffic Sniffing](2_candump_vcan0_traffic_sniffing.png)

### 3. Packet Logging & Replay / Injection Spoofing (`canplayer` & `cansend`)
Logged live bus traffic (`candump -l`) and demonstrated unauthenticated frame replay (`canplayer`) alongside direct arbitration ID spoofing (`cansend vcan0 19B#00000E0000000000` for door unlock and `188#01000000` for turn signals).

![CAN Packet Logging and Replay Testing](3_candump_logging_and_canplayer_replay.png)

### 4. Wireshark CAN Frame Dissection
Inspected raw `vcan0` traffic in Wireshark to decode the 11-bit CAN Arbitration Identifier (`0x13a`), Data Length Code (DLC), and hexadecimal payload bytes.

![Wireshark CAN Frame Dissection](4_wireshark_can_frame_dissection.png)

---

## Key Security Takeaways (ISO/SAE 21434 & AIS 189)
* **Vulnerability:** Classic CAN 2.0 lacks source authentication, encryption, and freshness counters, enabling arbitrary ECU spoofing from any connected node.
* **Mitigations:** Deploy **AUTOSAR SecOC** (Message Authentication Codes + freshness values), isolate safety-critical buses via a **Central Gateway**, and monitor bus anomalies via a **CAN IDPS / VSOC**.
* **Risk Assessment:** See [`TARA_Analysis.md`](TARA_Analysis.md) for the formal Threat Analysis and Risk Assessment.
