# DO NOT design your network like this!! // FREE CCNA // EP 6

**Tags:** #networking #network-design #enterprise-architecture #2-tier #3-tier #spine-leaf #multilayer-switch #ccna #boson #alvar-method
**Category:** Cybersecurity / LainNet
**YouTube Reference:** [NetworkChuck Free CCNA (200-301) Course — Episode 6](https://youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P)

---

## 1. Unconditional Truths (The Axioms)

- **Flat, Ad-Hoc Networks Do Not Scale:**  
  Daisy-chaining switches together without structure creates massive broadcast domains, single points of failure (SPOFs), unpredictable latency, and troubleshooting nightmares.
- **Hierarchy Separates Responsibility (Access → Distribution → Core):**  
  Enterprise networks scale cleanly by dividing devices into functional layers—connecting endpoints at the **Access Layer**, enforcing routing and security policy at the **Distribution Layer**, and moving traffic at maximum speed across the **Core Layer**.
- **2-Tier Collapses Core + Distribution; 3-Tier Splits Them:**  
  Small-to-medium campuses combine Core and Distribution into a single **Collapsed Core (Distribution) Layer** using **Multilayer (L3) Switches**. Large campuses separate them so the Core stays purely fast.
- **Redundancy Without Loop Control Breaks Layer 2:**  
  Ethernet frames have **no Time-To-Live (TTL)** field. Adding backup cables between Layer 2 switches without **Spanning Tree Protocol (STP)** or Layer 3 routing causes endless broadcast storms that crash the network in seconds.

---

## 2. Motivated Discovery: Why "Bad Networks" Collapse

Imagine building **NetworkChuck Coffee HQ** by simply plugging switch into switch into switch (*daisy-chaining*) as new desks, servers, and Raspberry Pis are added:

1. **The Single Point of Failure (SPOF) Problem:** If one switch in the middle loses power or gets unplugged, every switch downstream is completely cut off from the router and internet.
2. **The Bottleneck Problem:** Traffic from 50 endpoints funnels across a single 1 Gbps link between switches, starving critical servers.
3. **The Broadcast Storm & Security Problem:** Every device sits in one giant Layer 2 broadcast domain. One noisy NIC, ARP flood, or compromised laptop can see or disrupt everyone else.
4. **The "Where Do We Put Policy?" Problem:** Without a dedicated aggregation boundary, there is no clean place to apply **ACLs (Access Control Lists)**, **inter-VLAN routing**, or route summarization.

**Solution:** Cisco's **Hierarchical Network Design Models** (**2-Tier** and **3-Tier**) and modern **Spine-and-Leaf** data center topologies.

---

## 3. Architecture & Dependency Maps

### A. The 2-Tier Architecture (Collapsed Core)

Ideal for small-to-medium offices and single-building campuses (like *NetworkChuck Coffee*). It combines the **Core** and **Distribution** functions into a single tier powered by **Multilayer (Layer 3) Switches**:

![[ep06-nc-blackboard-2tier-architecture.jpg]]
*Figure 1: NetworkChuck's EP 6 blackboard diagram — Tier 1 (Access Layer L2 switches + endpoints) connecting up to Tier 2 (Distribution / Collapsed Core Multilayer L3 Switch) and out to the Router.*

```mermaid
graph TD
    WAN["🌐 WAN / Internet Router"] --- Dist["Tier 2: Distribution / Collapsed Core<br/>(Multilayer Layer 3 Switch)<br/>Inter-VLAN Routing • ACLs • Aggregation"]
    Dist --- SW1["Tier 1: Access Switch 1 (L2)"]
    Dist --- SW2["Tier 1: Access Switch 2 (L2)"]
    Dist --- SW3["Tier 1: Access Switch 3 (L2)"]

    SW1 --- PC1["💻 User Laptop"]
    SW2 --- SRV["🗄️ Local Server"]
    SW2 --- RPI["🍓 Raspberry Pi"]
    SW3 --- PC2["🖥️ Workstation"]
```

---

### B. The 3-Tier Enterprise Architecture (Full Hierarchical Model)

Used in large enterprises, multi-building campuses, and universities where hundreds of access switches would overwhelm a single collapsed tier:

```mermaid
graph TD
    subgraph Core ["Tier 3: Core Layer (High-Speed Backbone)"]
        C1["Core Switch 1 (L3)"] <---> C2["Core Switch 2 (L3)"]
    end

    subgraph Dist ["Tier 2: Distribution Layer (Policy & Aggregation)"]
        D1["Distribution Switch 1 (L3)"]
        D2["Distribution Switch 2 (L3)"]
    end

    subgraph Access ["Tier 1: Access Layer (Endpoint Connectivity)"]
        A1["Access Switch 1 (L2)"]
        A2["Access Switch 2 (L2)"]
        A3["Access Switch 3 (L2)"]
    end

    C1 --- D1
    C1 --- D2
    C2 --- D1
    C2 --- D2

    D1 --- A1
    D1 --- A2
    D2 --- A2
    D2 --- A3
```

---

### C. Spine-and-Leaf Preview (Modern Data Centers)

Traditional 3-Tier models optimize for **North-South** traffic (user → internet/server). Modern data centers and cloud environments are dominated by **East-West** traffic (server → server / microservice → microservice), where **Spine-and-Leaf** replaces 3-Tier:

- **Leaf Switches:** Connect directly to servers/racks; every Leaf connects to **every** Spine switch.
- **Spine Switches:** High-speed L3 backbone interconnecting all Leaf switches (no Leaf-to-Leaf or Spine-to-Spine links).
- **Payoff:** Predictable, equal latency (**maximum 2 hops** between any two servers) and zero blocked links via Layer 3 ECMP (Equal-Cost Multi-Pathing).

---

## 4. First-Principles Mechanics: Inside Each Layer

### 1. Tier 1 — Access Layer (The Edge)
- **Primary Hardware:** Layer 2 Switches (high port density: 24/48 ports).
- **What Connects Here:** Endpoints—desktops, laptops, printers, IP phones, Wireless Access Points (APs), IoT devices, Raspberry Pis.
- **Core Responsibilities:**
  - **VLAN Membership:** Places ports into separate broadcast domains (e.g., Sales VLAN vs. Guest Wi-Fi VLAN).
  - **Power over Ethernet (PoE / 802.3af/at/bt):** Delivers electrical power over Cat5e/Cat6 cables to IP phones, cameras, and Wireless APs.
  - **Edge Security:** Port Security (MAC limits), DHCP Snooping, Dynamic ARP Inspection (DAI), and BPDU Guard.

### 2. Tier 2 — Distribution Layer (The Brain & Enforcer)

![[ep06-boson-courseware-distribution-layer.jpg]]
*Figure 2: Boson CCNA 200-301 Courseware excerpt shown in EP 6 — official exam breakdown of the Distribution Layer's responsibilities and the Hierarchical / Spine-Leaf curriculum outline.*

As highlighted in the **Boson CCNA Courseware** excerpt shown in Episode 6, the Distribution Layer (also called the **Aggregation Layer**) is the **intermediary** between Access and Core:
- **Primary Hardware:** **Multilayer (Layer 3) Switches** (switches capable of both L2 switching and L3 IP routing in hardware ASICs).
- **Aggregation Point:** Bundles uplinks from multiple Access switches into one central boundary.
- **Inter-VLAN Routing:** Routes traffic between different VLANs/subnets so Access switches don't need an external "router-on-a-stick."
- **Security & Policy Enforcement:** The **ideal place** for **Management ACLs**, traffic filtering, **IPS filtering**, and **Route Filtering**.
- **Route Summarization:** Condenses dozens of Access subnets into clean summary routes before advertising them to the Core.
- **Next-Hop Redundancy:** Runs First Hop Redundancy Protocols (**HSRP / VRRP / GLBP**) so endpoints never lose their Default Gateway if one Distribution switch fails.

### 3. Tier 3 — Core Layer (The Highway)
- **Primary Hardware:** High-capacity Layer 3 Core Switches / Chassis Switches (10G / 40G / 100G+ fiber uplinks).
- **Core Responsibilities:**
  - **Pure Speed & Availability:** Switch packets across the campus as fast as physics allows with full hardware redundancy.
  - **The Golden Rule of the Core:** **DO NOT** put ACLs, packet inspection, QoS classification, or complex filtering in the Core layer—those slow down forwarding and belong in the **Distribution Layer**.

---

### L2 Switch vs. Multilayer (L3) Switch vs. Router

| Device | OSI Layer | Primary Job | Speed Mechanism | Typical Tier |
| :--- | :---: | :--- | :--- | :--- |
| **Layer 2 Switch** | Layer 2 | Forward frames via MAC address (CAM table) | Hardware ASICs (wire-speed) | **Access Layer** |
| **Multilayer (L3) Switch** | Layer 2 & 3 | L2 switching **+** hardware-accelerated Inter-VLAN routing (SVIs) | Hardware ASICs / CEF | **Distribution / Core** |
| **Router** | Layer 3 | WAN connectivity, NAT, complex VPNs, ISP peering | Software/CPU + specialized engines | **WAN Edge / Internet** |

---

### Redundancy & Switching Loops (Why STP Matters)

When you add redundant links between switches for high availability, you accidentally create a **Layer 2 Loop**:
1. A host sends an ARP Broadcast (`FF:FF:FF:FF:FF:FF`).
2. Switch A floods it out both uplinks to Switch B and Switch C.
3. Switch B floods it to Switch C, and Switch C floods it right back to Switch A—**forever**.
4. **Why doesn't it stop?** Unlike Layer 3 IP packets (which have a **TTL** counter that hits `0` and drops), Layer 2 Ethernet frames have **no TTL**.
5. **The Fix — Spanning Tree Protocol (STP / IEEE 802.1D / 802.1w RSTP):** Switches elect a **Root Bridge** and automatically place redundant L2 ports into a **Blocking/Discarding** state until a primary cable fails—preventing loops while preserving failover.

---

## 5. CCNA 200-301 Exam Checkpoints

| Question / Scenario | Correct Design Choice | Why |
| :--- | :--- | :--- |
| Small-to-medium office (~100–300 users) wanting redundancy without buying separate Core chassis switches | **2-Tier (Collapsed Core)** | Merges Core + Distribution into redundant L3 Multilayer switches, saving cost and complexity. |
| Large multi-building enterprise campus needing isolated distribution blocks and a ultra-fast backbone | **3-Tier Hierarchical** | Separates Core speed from Distribution policy/aggregation. |
| Where should **ACLs, route filtering, IPS filtering, and inter-VLAN routing** be configured? | **Distribution Layer** | Classic CCNA exam trap: never put slow packet filtering in the Core layer. |
| Modern data center with heavy server-to-server (**East-West**) traffic | **Spine-and-Leaf** | Guarantees consistent low-latency hops and active-active L3 bandwidth. |

---

## 6. Cybersecurity Threat Modeling (Offensive & Defensive)

1. **Flat Network Lateral Movement:**
   - *In Simple Words:* A hotel where every room shares one unlocked hallway and no keycards exist—break into one closet, walk into the vault.
   - *Attack:* Without Distribution-layer VLAN segmentation and ACLs, an attacker who phishes one user workstation can directly scan and pivot to finance servers, domain controllers, or IoT devices.
   - *Defense:* Segment users, servers, management, and guest Wi-Fi into separate VLANs at the **Access Layer** and enforce **ACLs** at the **Distribution Layer**.
2. **STP Root Bridge Hijacking (Layer 2 MITM / DoS):**
   - *In Simple Words:* Yelling *"I'm the main intersection now!"* so every car in the city drives through your front yard—or gets stuck in traffic.
   - *Attack:* An attacker plugs into an Access port and sends forged **BPDUs** with priority `0` to become the STP **Root Bridge**, forcing network traffic through their machine or causing constant topology recalculations.
   - *Defense:* Enable **BPDU Guard** and **Root Guard** on Access Layer ports facing end devices.
3. **Single Point of Failure (Availability Attack):**
   - *In Simple Words:* One cut wire turns off the whole building.
   - *Attack/Risk:* Daisy-chained or single-uplink designs violate the **Availability** pillar of the CIA Triad—a single fiber cut, power supply failure, or DoS against one switch isolates entire departments.
   - *Defense:* Dual-homed uplinks from Access to two Distribution switches, HSRP/VRRP gateway redundancy, and redundant power supplies.

---

## 7. Socratic Checkpoint Drills

1. *In a 3-Tier enterprise network, a junior admin configures complex security ACLs on the **Core** switches instead of the **Distribution** switches. Why is this an architectural mistake?*
2. *Why can a **2-Tier (Collapsed Core)** design use a **Multilayer (L3) Switch** instead of a traditional router to connect multiple Access switches and VLANs together?*
3. *You plug a second backup Ethernet cable directly between two Layer 2 Access switches to add redundancy, and suddenly the entire office network freezes within seconds. What happened at Layer 2, and why didn't a TTL stop it?*
4. *Why is a **Spine-and-Leaf** architecture better suited for a modern cloud data center than a traditional **3-Tier** campus model?*
