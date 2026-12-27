# 🔋 Battery Pack SOC & SOH Monitoring System

Monitors a **7S7P lithium-ion (18650) battery pack** and estimates its state of charge (SOC) and state of health (SOH).

![Pack](https://img.shields.io/badge/Pack-7S7P_(49_cells)-1b6ca8?style=flat-square)
![Cells](https://img.shields.io/badge/Cells-18650_Li--ion-2c7da0?style=flat-square)

## How it works

```mermaid
flowchart LR
    A[7S7P battery pack] --> B[Voltage monitoring]
    A --> C[Current sensing]
    B --> D[Microcontroller]
    C --> D
    D --> E[SOC estimate]
    D --> F[SOH estimate]
```

## Features
- State of charge estimation
- Battery health monitoring and performance diagnostics
- Multi-cell safety monitoring

## Applications
Electric vehicles · Energy storage · Battery management research

## 📸 Actual Hardware Implementation

### 1. Battery Pack Overview
![Battery Pack](images/battery-pack-front.jpeg)

### 2. DALY Battery Management System
![DALY BMS](images/bms-module.jpeg)

### 3. Internal Cell Connections
![Battery Connections](images/battery-cell-connections.jpeg)

### 4. Complete Battery Assembly
![Battery Assembly](images/battery-pack-assembly.jpeg)


## 🚧 Project Development Status

**Current Status: Hardware Prototype Assembled – Monitoring Integration Pending**

The 7S7P lithium-ion battery pack has been assembled using 49 18650 lithium-ion cells and a DALY 7S 24V 40A Battery Management System (BMS).

The next development phase involves integrating an Arduino UNO with a voltage divider circuit and an ACS712 30A current sensor for battery parameter monitoring.

### Implementation Status

| Component / Feature | Status |
|---|---|
| 7S7P Battery Pack Assembly | Completed |
| DALY Battery Management System | Installed |
| Arduino UNO Integration | Pending |
| Voltage Sensing | Pending |
| Current Sensing (ACS712 30A) | Pending |
| SOC Estimation | Planned |
| SOH Estimation | Planned |
| Testing and Validation | Pending |

*Experimental measurements and performance validation will be documented as development progresses.*

## ⚙️ System Architecture

The proposed monitoring system uses an Arduino UNO to acquire battery voltage and current measurements.

### System Workflow

```text
       7S7P Lithium-ion Battery Pack
                    |
              DALY 7S BMS
                    |
          +---------+---------+
          |                   |
    Voltage Divider       ACS712 30A
          |                   |
          +---------+---------+
                    |
                Arduino UNO
                    |
             Data Processing
                    |
             SOC & SOH Estimation
```

**Note:** Sensor integration and software implementation are planned for the next development phase. This diagram represents the proposed architecture.
