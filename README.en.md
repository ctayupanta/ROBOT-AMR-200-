<div align="center">

# TAYULABS AMR 200

**Autonomous Mobile Robot | Industrial Mobile Robotics**

<img src="images/amr-200-pro-front.png" alt="AMR 200 with touchscreen tower" width="720">

**Designed by TAYULABS · Ecuador**

[Español](README.md) · [Architecture (ES)](docs/arquitectura.md) · [Website](https://www.tayulabs.com/)

</div>

## Overview

TAYULABS AMR 200 is an autonomous mobile robot platform designed for internal material transport in industrial environments. Its architecture is based on ROS 2 and combines LiDAR navigation, computer vision, differential drive control and wireless communications. The modular AISI 304 stainless steel chassis features a patterned load deck and perimeter RGB LED status lighting.

**Development status:** CAD design and development. Payload, autonomous navigation, battery runtime and operational safety are subject to testing. Images are CAD representations rather than photographs of a certified commercial product.

## Configurations

| AMR 200 Base | AMR 200 Pro |
| :---: | :---: |
| <img src="images/amr-200-base-front.png" width="400" alt="Base model"> | <img src="images/amr-200-pro-front.png" width="400" alt="Pro model"> |
| Flat cargo platform | Optional tower with 10-inch touchscreen |

## Design specifications

| Parameter | Specification |
| --- | --- |
| Target payload | 200 kg |
| Chassis | AISI 304 stainless steel |
| Load deck | Anti-slip pattern |
| Main processor | Quad-core 64-bit ARM CPU at 2.4 GHz |
| Robotics middleware | ROS 2 |
| Drive system | Differential drive, two driven wheels and four support wheels |
| Motors | 2 × 24 V DC, 150 W each |
| Motor control | Independent electronic controller and power drivers |
| Navigation | LiDAR and onboard processing |
| Computer vision | Camera-based perception |
| Distance sensors | Three: left, right and rear |
| Connectivity | Wi-Fi, Bluetooth and LoRa |
| HMI | Optional 10-inch touchscreen |
| Status lighting | Perimeter RGB LED strip |
| Power | Rechargeable battery, 24 V drive system |

## ROS 2 architecture

Planned capabilities include SLAM-based mapping and localization, Nav2 path planning, obstacle detection, computer vision, differential drive control, odometry, local mission configuration and wireless telemetry. These capabilities require integration and validation on the physical platform.

## Applications

Warehouse logistics, material handling, production line replenishment, packing facilities and mobile robotics research. Suitability for specific environments depends on risk assessment and validation.

## Gallery

| Rear view | Underside |
| :---: | :---: |
| <img src="images/amr-200-pro-rear.png" width="400" alt="Rear view"> | <img src="images/amr-200-pro-bottom.png" width="400" alt="Underside view"> |

## Repository scope

This is a public project showcase. Source code, firmware, editable CAD files, component-level details and manufacturing instructions are not included. It is not an executable ROS 2 package. No open-source license is granted by this documentation release.

Developed by **TAYULABS — Ecuador**. Visit [www.tayulabs.com](https://www.tayulabs.com/) for project and integration inquiries.
