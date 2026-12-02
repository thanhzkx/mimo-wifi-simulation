
<h1 align="center">WiFi MIMO System Simulation</h1>

<p align="center">
  Wireless Communication, MIMO Techniques and Performance Analysis
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-Simulation-E16737?style=flat-square">
  <img src="https://img.shields.io/badge/MIMO-Wireless-007ACC?style=flat-square">
  <img src="https://img.shields.io/badge/QPSK-Modulation-15803D?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

A MATLAB-based simulation project for analyzing wireless communication performance using SISO and MIMO transmission techniques.

The project evaluates bit error rate (BER) under different signal-to-noise ratio (SNR) conditions using QPSK modulation, Rayleigh fading, and AWGN.

## Key Features

- SISO baseline simulation
- Alamouti STBC spatial diversity
- Spatial multiplexing with MMSE detection
- Adaptive MIMO with SNR-based mode switching
- Configurable antenna and simulation parameters
- BER versus SNR performance analysis

## System Design

### System Architecture

![Architecture](assets/images/system-architecture.png)

## Simulation Results

### SISO

![SISO](assets/images/siso-ber.png)

### Spatial Diversity

![Spatial Diversity](assets/images/diversity-ber.png)

### Spatial Multiplexing

![Spatial Multiplexing](assets/images/multiplexing-ber.png)

### Adaptive MIMO

![Adaptive MIMO](assets/images/adaptive-ber.png)

### Performance Comparison

![BER Comparison](assets/images/ber-comparison.png)

## Simulation Models

| Model | Configuration | Detection |
| :--- | :--- | :--- |
| SISO | 1 × 1 | Zero-Forcing |
| Spatial Diversity | 2 × 1 | Alamouti STBC / MRC |
| Spatial Multiplexing | 2 × 2 (default) | MMSE |
| Adaptive MIMO | 2 × 2 (default) | Alamouti / ZF |

## Tools

| Software | Purpose |
| :--- | :--- |
| MATLAB | Communication system simulation |
| MATLAB Plotting | BER and SNR visualization |
| Microsoft Word | Technical documentation |

## Project Files

- `simulation/SISO.m` — SISO baseline
- `simulation/Spatial_Diversity.m` — Alamouti STBC
- `simulation/Spatial_Multiplexing.m` — MMSE detection
- `simulation/Adaptive.m` — Adaptive MIMO
- `docs/Report.docx` — Technical report

---

<p align="center">
  Nguyen Minh Thanh
</p>
