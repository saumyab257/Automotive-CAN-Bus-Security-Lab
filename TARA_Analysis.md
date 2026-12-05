# Threat Analysis and Risk Assessment (TARA)
**Standards:** ISO/SAE 21434 and AIS 189

## 1. Door Lock ECU (CAN ID 0x19B)
* **Security Property:** Integrity and Authenticity
* **Threat Scenario:** Unauthorized CAN frame injection unlocks vehicle doors without key fob authentication.
* **Feasibility:** High (Classic CAN lacks encryption and message authentication).
* **Impact:** High (Physical intrusion and vehicle theft).
* **Risk Level:** Critical
* **Mitigation:** Implement AUTOSAR SecOC (MAC + freshness counter) and Central Gateway ID filtering.

## 2. Instrument Cluster Turn Signals (CAN ID 0x188)
* **Security Property:** Integrity and Availability
* **Threat Scenario:** Spoofed CAN frames trigger false turn indicators or alter dashboard readings.
* **Feasibility:** High (Broadcast bus allows arbitrary frame injection from compromised nodes).
* **Impact:** High Safety Impact (Misleads surrounding drivers on the road).
* **Risk Level:** High
* **Mitigation:** Isolate infotainment from chassis/body CAN via a secure gateway and deploy CAN IDPS.

## 3. In-Vehicle CAN Bus (vcan0)
* **Security Property:** Availability
* **Threat Scenario:** High-priority arbitration ID flooding (0x000) causes Denial-of-Service (DoS).
* **Feasibility:** High (dominant 0-bit priority wins bus arbitration continuously).
* **Impact:** Severe Safety Impact (Loss of real-time ECU telemetry and control).
* **Risk Level:** Critical
* **Mitigation:** Configure transceiver rate-limiting, bus-off recovery controls, and anomaly monitoring. 
