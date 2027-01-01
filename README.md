# 2D SAR Target Reconstruction Using Matched Filtering

**A MATLAB-based implementation of Synthetic Aperture Radar (SAR) imaging using range and azimuth matched filtering techniques.**

![MATLAB](https://img.shields.io/badge/MATLAB-Implementation-orange)
![Domain](https://img.shields.io/badge/Domain-Digital%20Signal%20Processing-blue)
![Application](https://img.shields.io/badge/Application-Radar%20Imaging-green)

---

## Project Overview

This project focuses on the reconstruction of a two-dimensional target image using Synthetic Aperture Radar (SAR) signal processing techniques.

The implementation uses MATLAB to simulate radar echo signals and reconstruct target locations through matched filtering. It explores radar signal generation, range compression, azimuth processing, and image reconstruction to understand the fundamentals of SAR imaging and Digital Signal Processing.

The project also includes 3D reflectivity visualisation and cross-verification of reconstructed target locations against their original input coordinates.

## Project Objectives

- Understand the fundamental principles of Synthetic Aperture Radar.
- Simulate radar echo signals and generate raw SAR data.
- Implement matched filtering for range compression.
- Perform azimuth compression for target focusing.
- Reconstruct a two-dimensional SAR target image.
- Visualise signal processing stages using MATLAB.
- Verify reconstructed target locations against original coordinates.

## Technologies and Concepts Used

- **Programming Language:** MATLAB
- **Domain:** Digital Signal Processing
- **Imaging Technique:** Synthetic Aperture Radar
- **Processing Technique:** Matched Filtering
- **Signal Processing:** Range Compression and Azimuth Compression
- **Visualisation:** 2D and 3D Plotting

## System Block Diagrams

This section illustrates the system architecture and processing workflow involved in the SAR target reconstruction process.

### 1. SAR System Block Diagram

![SAR System Block Diagram](diagrams/sar_system_block_diagram.png)

### 2. Signal Processing Flowchart

![Signal Processing Flowchart](diagrams/signal_processing_flowchart.png)

## Methodology

The project follows a sequence of signal processing operations to obtain a focused two-dimensional target representation.

### 1. Raw Radar Data Generation

Simulated radar echo signals are generated based on the target coordinates and radar system parameters.

The resulting raw data matrix contains complex signal information representing the received radar echoes.

### 2. Range Compression

Matched filtering is applied along the fast-time or range dimension.

This process concentrates the received signal energy along the range direction, improving the ability to distinguish targets at different distances.

### 3. Azimuth Compression

Azimuth processing is performed along the slow-time dimension.

The phase variations associated with radar platform movement are processed to focus the target responses along the azimuth direction.

### 4. 2D Target Reconstruction

The range-compressed and azimuth-compressed data are used to obtain the final focused two-dimensional target representation.

### 5. Visualisation and Verification

The reconstructed image is displayed using MATLAB. A 3D reflectivity plot is also generated to visualise signal amplitude variations.

Finally, the reconstructed target hotspots are visually compared with the original input target coordinates.

## MATLAB Implementation

The implementation is developed using MATLAB and covers the visualisation and verification of the SAR reconstruction process.

### Signal Processing Visualisation

Three processing stages are displayed using MATLAB subplots:

1. **Raw Data Matrix:** Visualisation of the received radar echo data before compression.
2. **After Range Compression:** Visualisation of the data after range matched filtering.
3. **After Azimuth Compression:** Visualisation of the focused target image after azimuth processing.

### 3D Reflectivity Visualisation

A 3D mesh plot is generated using the final azimuth-compressed data.

The plot represents:

- X-axis: Fast time / Range.
- Y-axis: Slow time / Azimuth.
- Z-axis: Signal amplitude.

This provides a three-dimensional representation of the reconstructed target reflectivity.

### Cross-Verification of Target Coordinates

The time-domain axes are converted into spatial coordinates using:

**Range distance:**

R = (c × τ) / 2

**Azimuth distance:**

Y = v × η

Where:

- R = Range distance.
- c = Speed of light.
- τ = Fast-time delay.
- Y = Azimuth distance.
- v = Radar platform velocity.
- η = Slow time.

The original target coordinates are overlaid on the reconstructed image using red circular markers.

This allows visual comparison between the expected target positions and the reconstructed radar responses.

## Results and Visualisation

The project generates the following outputs:

### 1. SAR Processing Stages

Visual comparison of raw radar data, range-compressed data, and azimuth-compressed data.

![SAR Processing Stages](results/processing_stages.png)

### 2. 3D Reflectivity Target Map

Three-dimensional representation of the reconstructed target signal amplitudes.

![3D Reflectivity Map](results/3d_reflectivity.png)

### 3. Target Coordinate Cross-Verification

Visual comparison of reconstructed target hotspots with the original input target coordinates.

![Target Cross Verification](results/cross_verification.png)

## How to Run the Project

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the project directory.
4. Open the main MATLAB script.
5. Run the script to execute the SAR reconstruction and visualisation process.

```matlab
run('main.m')
```

## Repository Structure

```text
2D-SAR-Target-Reconstruction/
│
├── README.md
│
├── src/
│   ├── main.m
│   └── supporting_functions.m
│
├── diagrams/
│   ├── sar_system_block_diagram.png
│   └── signal_processing_flowchart.png
│
└── results/
    ├── processing_stages.png
    ├── 3d_reflectivity.png
    └── cross_verification.png
```

## Applications of SAR Technology

Synthetic Aperture Radar has several applications in real-world scenarios, including:

- Remote sensing and Earth observation.
- Terrain mapping and geographical monitoring.
- Environmental and agricultural monitoring.
- Disaster management and flood mapping.
- Radar-based imaging and research.

## Future Scope

Potential improvements and extensions include:

- Exploring alternative SAR image reconstruction algorithms.
- Studying the effects of noise on reconstructed images.
- Analysing range and azimuth resolution.
- Comparing different matched filtering approaches.
- Investigating more advanced SAR imaging techniques.

## Author

**Pavithra K**

Electronics and Communication Engineering

---

*An exploration of Digital Signal Processing through Synthetic Aperture Radar imaging and MATLAB-based reconstruction.*
