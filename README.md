# 🛰️ SARAT-RASID | SARI-II Mission

### 6U CubeSat Concept for Remote Oil and Gas Pipeline Monitoring

**Finalist team: top 6 of 600+ participating teams**

---

## Project Overview

SARAT-RASID is a 6U CubeSat mission concept for the SARI-II program, run by the Saudi Space Agency (SSA) with Aramco Digital.

It monitors remote oil and gas pipelines by combining satellite IoT communication with Earth Observation (EO) imagery. Sensors along the pipeline send data to the satellite. The satellite relays it to a ground station, and the ground segment processes it and delivers monitoring information to Aramco Digital.

## Mission Objectives

- Connect pipeline sensors that sit beyond cellular coverage.
- Track critical pipeline conditions.
- Relay IoT sensor data through a 6U CubeSat.
- Capture multispectral VNIR imagery for site context.
- Deliver data to Aramco Digital through a secure ground processing system.

## System Architecture

The mission has four segments.

<p align="center">
  <img width="700" alt="System architecture" src="<img width="504" height="365" alt="image" src="https://github.com/user-attachments/assets/258cecf2-43d0-4822-a276-56705617ff3d" />
" />
</p>

**1. In-Field IIoT Segment**
- Sensors measure pressure, vibration, temperature, and methane.
- An edge gateway filters anomalies and processes data in the field.

**2. Space Segment**
- An NB-IoT receiver is the primary payload. It receives sensor data and relays it.
- A multispectral VNIR camera is the secondary payload for Earth Observation.

**3. Ground Segment**
- The ground station receives satellite data.
- It links the satellite to the ground infrastructure.

**4. Data Segment**
- Processes and organizes the received data.
- Delivers monitoring information to Aramco Digital through a secure cloud environment.

## My Role and Contributions

I am a Computer Science team member. I worked on the Data Segment and the software design.

- Designed the data path from field sensors to Aramco Digital.
- Worked on edge detection concepts that flag abnormal sensor readings.
- Contributed to the communication link budget.
- Designed the ground software workflow.
- Supported data flow and integration between the segments.

## Key Technologies and Concepts

- 6U CubeSat
- Industrial Internet of Things (IIoT)
- NB-IoT and Non-Terrestrial Networks (NTN)
- Edge anomaly detection
- Earth Observation (EO)
- Multispectral VNIR camera
- Ground segment and data processing
- Secure cloud data delivery

## Achievement

Team Sarat represented Taif University and reached the finals as one of six teams out of more than 600 in the SARI-II program.

We presented our mission concept, system architecture, and preliminary design at the Preliminary Design Review (PDR).

## Project Gallery

<p align="center">
  <img width="273" height="338" alt="Team Sarat" src="https://github.com/user-attachments/assets/967e8428-7794-4723-a662-47af833f18fb" />
</p>

## Official Program

- [Saudi Space Agency: SARI-II](https://ssa.gov.sa/Sari2-ar/)
- [Announcement on X](https://x.com/tumoments/status/2097715004417904671)
