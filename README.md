# 🚦 Location-Based Hazard Warning System (Veins 5.2)

This project simulates a **Vehicle-to-Vehicle (V2V)** communication scenario for preventing chain accidents in hazardous road conditions (e.g., black ice, oil spills).

## 📌 Project Scenario
Unlike standard accident scenarios where vehicles react *after* a crash, this system is **proactive**:
1.  A virtual **"Hazard Zone"** is defined at a specific coordinate (e.g., Road Position > 200m).
2.  The first vehicle entering this zone detects the danger via simulated sensors.
3.  It immediately **broadcasts a warning message** to vehicles behind.
4.  Receiving vehicles automatically **reduce speed** and change visual status (Color) before entering the danger zone.

## 🛠️ Technical Implementation
* **Simulator:** Veins 5.2 (OMNeT++ & SUMO)
* **Algorithm:** Geocast / Flooding
* **Key Logic:**
    * `TraCIDemo11p.cc`: Modified to include coordinate checking (`mobility->getPositionAt`).
    * Dynamic Speed Control: Used `traciVehicle->setSpeed()` for realistic braking.

## 🚀 How to Run
1.  Import the project into OMNeT++ IDE.
2.  Start the `omnetpp.ini` simulation.
3.  Observe vehicles changing color to **Purple** (Hazard Detected) and **Yellow** (Warning Received).
