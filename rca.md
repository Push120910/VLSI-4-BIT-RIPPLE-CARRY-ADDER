
# 4-Bit Ripple Carry Adder using Cadence Virtuoso

<div align="center">

# Full-Custom CMOS Implementation of a 4-Bit Ripple Carry Adder

**GPDK180 (180 nm CMOS) • Cadence Virtuoso • Spectre Simulation • DRC Clean • LVS Matched**

---

### Department of Electronics and Communication Engineering
### The National Institute of Engineering, Mysuru

**Course:** Principles of Digital VLSI (BEC606)

</div>

---

# Acknowledgement

This project was successfully completed under the valuable guidance of **Dr. Yajunath Kaliyath**, Assistant Professor, Department of Electronics and Communication Engineering, The National Institute of Engineering, Mysuru. His continuous guidance, technical expertise, and encouragement were instrumental throughout the design, simulation, layout implementation, and verification phases of this project.

We also express our sincere gratitude to the Department of Electronics and Communication Engineering for providing access to the Cadence Virtuoso design environment and laboratory facilities.

Special thanks to my project partner **Navyashree N.** for her teamwork, cooperation, and dedication throughout every stage of the project.

---

# Project Information

| Parameter | Details |
|------------|---------|
| **Project Title** | Design of 4-Bit Ripple Carry Adder |
| **Course** | Principles of Digital VLSI |
| **Technology Node** | GPDK180 (180 nm CMOS) |
| **EDA Tool** | Cadence Virtuoso |
| **Simulation Engine** | Spectre |
| **Design Style** | Full-Custom CMOS |
| **Verification** | DRC & LVS |

---

# Team

| Name | Role |
|------|------|
| Pushpa M | Design, Layout & Documentation |
| Navyashree N | Design, Verification & Documentation |

---

# Design Flow

```text
CMOS Logic Gates
      │
      ▼
AND → OR → XOR
      │
      ▼
Half Adder
      │
      ▼
Full Adder
      │
      ▼
4-Bit Ripple Carry Adder
      │
      ▼
Physical Layout
      │
      ▼
Transient Simulation
      │
      ▼
DRC ✔
LVS ✔
```

---

# Project Overview

This project demonstrates the complete Full-Custom CMOS implementation of a 4-Bit Ripple Carry Adder using the Cadence Virtuoso Design Environment in GPDK180 technology. A hierarchical bottom-up methodology was adopted in which every logic gate was individually designed, simulated, converted into reusable symbols, implemented as a physical layout, and verified before integration into higher-level arithmetic circuits.

---

# Logic Gate Design

> **For every block below, insert your screenshots in the same order:**  
> **Schematic → Symbol → Layout → Waveform**

---

# 1. AND Gate

## Objective

Implements logical multiplication using CMOS NAND followed by an inverter.

### Schematic

<img width="711" height="554" alt="image" src="https://github.com/user-attachments/assets/5dd1bff8-7edb-48a1-bb96-475e776a578b" />

### Symbol


<img width="1411" height="699" alt="image" src="https://github.com/user-attachments/assets/fc7cde91-f2a9-4efe-af22-124cfecbd8e5" />


### Layout

> <img width="719" height="432" alt="image" src="https://github.com/user-attachments/assets/712e1716-029c-437b-b15d-74acef40f311" />



### Functional Verification

The transient waveform verifies that the output becomes HIGH only when both inputs are HIGH.

<img width="1267" height="581" alt="image" src="https://github.com/user-attachments/assets/0c366e43-363e-4ff6-8dcc-53f3a67f5dcd" />


---

# 2. OR Gate

## Objective

Implements logical addition using CMOS NOR followed by an inverter.

### Schematic

<img width="711" height="554" alt="image" src="https://github.com/user-attachments/assets/11bf5efa-260b-4d6e-9676-1af43a06baeb" />


### Symbol

<img width="1411" height="700" alt="image" src="https://github.com/user-attachments/assets/38ca1967-f727-4c4e-b67d-4ebf2d5e15a1" />


### Layout

<img width="616" height="533" alt="image" src="https://github.com/user-attachments/assets/5658aa61-69c1-4388-b43c-afcae944b96d" />


### Functional Verification

The waveform validates the OR truth table.

<img width="1110" height="709" alt="image" src="https://github.com/user-attachments/assets/08c24988-fb6d-478b-99ba-386c1f7792c8" />

---

# 3. XOR Gate

## Objective

Generates the SUM function required for arithmetic circuits.

### Schematic

<img width="711" height="554" alt="image" src="https://github.com/user-attachments/assets/8e6604d0-d7e0-453d-8855-6df55db4f459" />

### Symbol

<img width="712" height="554" alt="image" src="https://github.com/user-attachments/assets/eb3d2eb8-e238-4b6c-8f20-2c86ef746728" />


### Layout

<img width="616" height="533" alt="image" src="https://github.com/user-attachments/assets/c914f4c3-fc4c-4b66-9fe7-0b26d1687e95" />

### Functional Verification

The waveform confirms HIGH output only when inputs differ.

<img width="1123" height="720" alt="image" src="https://github.com/user-attachments/assets/a7444e0e-d39c-4a02-8a44-79eba7d9c3a3" />



---

# 4. Half Adder

### Schematic

<img width="712" height="555" alt="image" src="https://github.com/user-attachments/assets/03c63a6e-cdb4-48de-b78a-9ac2f0c05e68" />


### Symbol

<img width="1411" height="699" alt="image" src="https://github.com/user-attachments/assets/aed50e3c-a12a-46d2-bbc6-bc8f9ddf5278" />


### Layout

<img width="616" height="533" alt="image" src="https://github.com/user-attachments/assets/1b89b95b-87df-44ed-9a5e-14bdd3c01df9" />


### Functional Verification

The waveform validates correct Sum and Carry generation.

<img width="1261" height="558" alt="image" src="https://github.com/user-attachments/assets/2b20d179-42aa-4378-a29e-401048d3a740" />


---

# 5. Full Adder

### Schematic

<img width="711" height="554" alt="image" src="https://github.com/user-attachments/assets/a795a280-7206-4503-bd0c-4629963bdfc2" />


### Symbol

<img width="711" height="555" alt="image" src="https://github.com/user-attachments/assets/fed6ce58-01de-4993-84f3-6de8d83954fb" />


### Layout

<img width="1111" height="486" alt="image" src="https://github.com/user-attachments/assets/8c2f6efb-c13f-4c6a-ad75-9af2ebfac2c0" />


### Functional Verification

All eight input combinations were verified successfully.
<img width="1254" height="537" alt="image" src="https://github.com/user-attachments/assets/3c11e61f-66e4-402a-aab3-bae56ce7b5cd" />

---

# 6. 4-Bit Ripple Carry Adder

## Architecture

Four Full Adders were cascaded to realize the complete Ripple Carry Adder.

### Top-Level Schematic

<img width="888" height="429" alt="image" src="https://github.com/user-attachments/assets/454fede6-fbbc-4f48-b658-f25ebf538d49" />

This can be done for 8 bit in the same manner , the schematic of which is attached below 
<img width="891" height="354" alt="image" src="https://github.com/user-attachments/assets/bdfb2a39-e953-4360-a81a-cb069f7cfec9" />

### Symbol

<img width="711" height="554" alt="image" src="https://github.com/user-attachments/assets/cd393a04-7a05-4af1-b9d6-b4af428d9b70" />


### Layout

<img width="1641" height="566" alt="image" src="https://github.com/user-attachments/assets/3f12e81b-db5c-4456-b282-967872a85884" />


### Functional Verification

The ripple propagation delay is observed through transient simulation.

<img width="1261" height="663" alt="image" src="https://github.com/user-attachments/assets/c9e820f5-9d45-47ff-a2b7-cac6035877dc" />

<img width="1268" height="710" alt="image" src="https://github.com/user-attachments/assets/afb4ca35-11bf-4ec6-bc93-3a614902daa8" />

---
# 7. Post Layout Verification
<img width="1264" height="542" alt="image" src="https://github.com/user-attachments/assets/611fd00c-3881-4794-8fea-c7db749a3d37" />



# Physical Verification

| Verification | Status |
|--------------|--------|
| Design Rule Check (DRC) | ✅ Passed |
| Layout Versus Schematic (LVS) | ✅ Matched |

---

# Results

- Successfully designed CMOS logic gates.
- Generated reusable hierarchical symbols.
- Implemented compact physical layouts.
- Verified functional correctness using Spectre simulations.
- Completed DRC and LVS verification.
- Demonstrated a complete full-custom CMOS VLSI design flow.

---

# Repository Structure

```text
4Bit-Ripple-Carry-Adder/
│── README.md
│── images/
│── report/
└── docs/
```

---

# References

1. Jan M. Rabaey, *Digital Integrated Circuits: A Design Perspective*.
2. Weste & Harris, *CMOS VLSI Design*.
3. Cadence Virtuoso Documentation.

---

<div align="center">

### Developed as part of the Principles of Digital VLSI Course

**Pushpa M • Navyashree N**

The National Institute of Engineering, Mysuru

</div>

