# 🏴‍☠️ Simulation of Blackhole Attacks in VANETs (Veins Framework)

## 🎓 Project Info
* **Course:** BLM4900 - Advanced Network Programming (İleri Ağ Programlama)
* **Student:** [Senin Adın Soyadın]
* **Instructor:** Assoc. Prof. Z. Cihan TAYŞİ
* **Frameworks:** Veins 5.2, OMNeT++, SUMO

---

## 📖 Abstract
This project demonstrates a specific **Denial of Service (DoS)** vulnerability in Vehicular Ad-Hoc Networks (VANETs) known as the **Blackhole Attack**. While standard routing protocols (like AODV or GPSR) assume that all nodes in the network are cooperative, this simulation introduces a **"Malicious Node"** that intentionally drops critical safety messages instead of relaying them.

The goal is to visualize the impact of a compromised network layer on traffic safety and to highlight the necessity of **Misbehavior Detection Systems (MDS)**, similar to the datasets studied in the course context (e.g., F2MD Sybil Attack datasets).

---

## 🚨 Scenario Description

### 1. The Normal Flow (Ideal Network)
In a healthy VANET environment, when a lead vehicle detects a hazard (e.g., an accident or braking event), it broadcasts a `WaveShortMessage`. Intermediate vehicles receive this message and act as **relays**, forwarding the packet to vehicles further behind (Multi-hop communication) to ensure the entire platoon is warned.

### 2. The Attack Vector (Blackhole Node)
In our simulation, we introduce a compromised vehicle (The Attacker). This node participates in the network handshake but executes a **Packet Drop** strategy:
* **Step 1:** The Attacker receives the warning message from the lead vehicle.
* **Step 2:** Instead of forwarding it to the rear vehicles, it silently discards (drops) the packet.
* **Step 3:** The communication chain is broken.

### 3. The Consequence
Vehicles located behind the Attacker **never receive the warning**. Unaware of the danger ahead, they fail to reduce speed, leading to potential collisions or "Phantom Traffic Jams" due to delayed reaction times.

---

## 🛠️ Technical Implementation

The simulation logic is implemented within the **Application Layer** of the Veins stack.

* **Modified File:** `TraCIDemo11p.cc`
* **Attack Logic:** A conditional check is implemented in the `onData()` message handling loop. Specific nodes are flagged as `MALICIOUS`.
* **Visual Indicators:**
    * 🟢 **Green Node:** Honest vehicle (Sends/Forwards messages).
    * ⚫ **Black Node:** Malicious Attacker (Drops messages).
    * 🔵 **Blue Node:** Victim vehicle (Uninformed due to packet loss).

### Code Snippet (Logic Representation)
```cpp
// Pseudocode for Blackhole Logic
void TraCIDemo11p::onData(WaveShortMessage* wsm) {
    if (this->myId == MALICIOUS_NODE_ID) {
        // ATTACK: Drop the packet
        bubble("DROPPING PACKET!");
        getParentModule()->getDisplayString().setTagArg("i", 1, "black");
        return; // Do NOT forward
    } else {
        // NORMAL BEHAVIOR: Forward the packet
        sendDown(wsm->dup());
    }
}
```
📊 Expected Results & Observations
When the simulation runs:

Lead Vehicle stops and turns Red, broadcasting a warning.

Malicious Node (Black) receives the message but does not relay it.

Victim Vehicles (Blue) behind the black node continue at full speed, oblivious to the stop event ahead, demonstrating the critical failure of the network.

🔗 References & Tools
Veins: The open source vehicular network simulation framework. http://veins.car2x.org/

SUMO: Simulation of Urban MObility.

OMNeT++: Discrete Event Simulator.

Context: Based on studies regarding Sybil Attacks and Misbehavior Detection in IVC.
