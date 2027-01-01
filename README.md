# 2D SAR Target Reconstruction Using Matched Filtering

### MATLAB-Based Synthetic Aperture Radar Imaging | Digital Signal Processing

![MATLAB](https://img.shields.io/badge/Language-MATLAB-orange)
![Domain](https://img.shields.io/badge/Domain-Digital%20Signal%20Processing-blue)
![Application](https://img.shields.io/badge/Application-Radar%20Imaging-0A7EA4)

---

## 1. Project Overview

Synthetic Aperture Radar (SAR) is a radar imaging technique that uses the movement of a radar platform to generate high-resolution two-dimensional representations of ground targets.

This project implements a 2D SAR target reconstruction system using MATLAB and matched filtering techniques. It explores the complete signal processing workflow, beginning with ground target definition and radar echo simulation, followed by range compression, azimuth compression and final target image reconstruction.

The reconstructed output is visualised through two-dimensional intensity maps and a three-dimensional reflectivity plot. The project also incorporates coordinate conversion and cross-verification to compare the reconstructed target locations with their original simulated positions.

The primary objective is to understand how Digital Signal Processing techniques can transform raw radar echo data into a focused two-dimensional target representation.

---

## 2. Project Objectives

- Understand the working principles of Synthetic Aperture Radar.
- Simulate radar echo signals corresponding to predefined ground targets.
- Generate and analyse the raw SAR data matrix.
- Implement matched filtering for range compression.
- Perform azimuth compression using Doppler signal processing.
- Reconstruct a focused two-dimensional target image.
- Visualise the signal processing stages using MATLAB.
- Generate a three-dimensional reflectivity representation.
- Convert time-domain coordinates into spatial coordinates.
- Verify reconstructed target locations against the original input coordinates.

---

## 3. Technologies and Concepts Used

| Category | Technology / Concept |
|---|---|
| Programming Language | MATLAB |
| Engineering Domain | Digital Signal Processing |
| Imaging Technology | Synthetic Aperture Radar |
| Signal Processing | Matched Filtering |
| Processing Dimension | Fast Time / Range |
| Processing Dimension | Slow Time / Azimuth |
| Frequency Domain Processing | FFT and IFFT |
| Visualisation | 2D Intensity Mapping |
| Visualisation | 3D Mesh Plot |
| Verification | Target Coordinate Comparison |

---

## 4. SAR System Block Diagram

The following block diagram illustrates the overall workflow of the proposed 2D SAR target reconstruction system.

![SAR System Block Diagram](sarblockdiagram.png)

### Description of Processing Stages

**Stage 1: Ground Targets**

Defines the target coordinates and reflectivity values used in the simulation.

**Stage 2: Raw Data Matrix**

Simulates radar echo returns using fast-time chirp signals and slow-time radar platform positions.

**Stage 3: Range Compression**

Processes the received radar echoes along the fast-time dimension using FFT, matched filtering and IFFT.

**Stage 4: Azimuth Compression**

Processes the signals along the slow-time dimension using Doppler processing, matched filtering and IFFT.

**Stage 5: Final Target Image**

Generates the reconstructed two-dimensional target representation and three-dimensional reflectivity plot.

---

## 5. Methodology

The SAR reconstruction process consists of the following major stages.

### 5.1 Ground Target Definition

The simulation begins by defining the ground target coordinates and their corresponding reflectivity values.

These predefined target positions serve as reference coordinates for evaluating the reconstruction output.

### 5.2 Raw Radar Data Generation

Radar echo signals are simulated based on the target geometry and radar system parameters.

The resulting raw data matrix contains complex radar signal information distributed across two dimensions:

- **Fast Time:** Represents the received signal delay associated with target range.
- **Slow Time:** Represents the radar platform movement along the azimuth direction.

The raw data contains phase variations that must be processed to obtain a focused target image.

### 5.3 Range Compression

Range compression is performed along the fast-time dimension.

A matched filtering technique is applied to the received radar echoes to concentrate signal energy along the range direction.

The processing involves:

1. Fast-time FFT.
2. Matched filtering.
3. Inverse FFT (IFFT).

This operation improves the ability to distinguish targets located at different ranges.

### 5.4 Azimuth Compression

Azimuth compression is performed along the slow-time dimension.

As the radar platform moves, the received echoes from a target exhibit phase variations associated with the changing observation geometry.

Azimuth processing uses Doppler information and matched filtering to focus the target responses along the azimuth direction.

The processing involves:

1. Slow-time FFT (Doppler processing).
2. Azimuth matched filtering.
3. Inverse FFT (IFFT).

### 5.5 Two-Dimensional Target Reconstruction

After range and azimuth compression, the processed radar data provides a focused two-dimensional representation of the simulated ground targets.

The magnitude of the reconstructed complex data is used for image visualisation.

### 5.6 Three-Dimensional Reflectivity Visualisation

A three-dimensional mesh representation is generated from the final azimuth-compressed data.

The surface illustrates the amplitude distribution of the reconstructed radar signal, where prominent peaks indicate strong target responses.

### 5.7 Target Coordinate Cross-Verification

The final reconstructed image is mapped from time-domain coordinates into spatial coordinates.

The original target coordinates are then overlaid on the reconstructed image to visually compare the expected target positions with the reconstructed hotspots.

---

## 6. MATLAB Implementation

The project is implemented in MATLAB using signal processing operations and visualisation functions.

### 6.1 SAR Processing Stage Visualisation

The implementation displays three important stages of the reconstruction process using MATLAB subplots.

**A. Raw Data Matrix**

Displays the magnitude of the simulated radar echo data before compression.

**B. After Range Compression**

Shows the concentration of radar signal energy along the range dimension after matched filtering.

**C. After Azimuth Compression**

Displays the final focused target responses after azimuth processing.

![SAR Processing Stages](sarstages.png)

### 6.2 3D Reflectivity Target Map

The reconstructed SAR data is represented using MATLAB's `mesh()` function.

The three-dimensional plot consists of:

- X-axis: Fast Time / Range (microseconds).
- Y-axis: Slow Time / Azimuth (seconds).
- Z-axis: Signal Amplitude.

The prominent peaks represent regions of stronger reconstructed radar signal responses corresponding to the simulated targets.

![3D SAR Reflectivity Target Map](sarreflectivitytargetmap.png)

### 6.3 Cross-Verification of Target Coordinates

An additional verification stage compares the original target coordinates with the reconstructed image.

The time axes are converted into spatial coordinates using the following relationships.

**Range Distance**

R = (c × τ) / 2

Where:

- R = Target range distance in metres.
- c = Speed of light.
- τ = Fast-time delay in seconds.

The division by two accounts for the two-way travel of the radar signal.

**Azimuth Distance**

Y = v × η

Where:

- Y = Azimuth distance in metres.
- v = Radar platform velocity.
- η = Slow time in seconds.

After coordinate conversion, the original target positions are overlaid on the reconstructed image using red circular markers.

This provides a visual comparison between the expected input target positions and the reconstructed radar responses.

The MATLAB implementation also displays the expected target coordinates in the Command Window for reference.

---

## 7. Results and Observations

The simulation produces the following outputs:

1. **Raw SAR Data:** The initial radar echo matrix containing unfocused signal information.
2. **Range-Compressed Data:** Signal energy becomes concentrated along the range dimension.
3. **Azimuth-Compressed Data:** Target responses become focused along the azimuth dimension.
4. **2D Target Reconstruction:** A focused representation of the simulated target locations.
5. **3D Reflectivity Map:** A three-dimensional visualisation of the reconstructed signal amplitude.
6. **Coordinate Cross-Verification:** A visual comparison of reconstructed target responses and original target coordinates.

The reconstructed output demonstrates the role of range and azimuth matched filtering in focusing simulated radar target responses.

---

## 8. Applications of Synthetic Aperture Radar

SAR technology has several applications in real-world imaging and remote sensing:

- Earth observation and remote sensing.
- Terrain mapping and geographical monitoring.
- Environmental monitoring.
- Agricultural monitoring.
- Flood mapping and disaster management.
- Radar-based imaging and research.

---

## 9. Future Scope

Potential extensions of this project include:

- Exploring alternative SAR image reconstruction algorithms.
- Analysing the effects of noise on reconstructed target images.
- Studying range and azimuth resolution.
- Comparing different matched filtering techniques.
- Investigating advanced SAR imaging and processing methods.
- Evaluating reconstruction accuracy using numerical error measurements.

---

## 10. Repository Structure

```text
2D-SAR-Target-Reconstruction/
│
├── README.md
│
├── main.m
│
├── sarstages.png
│
├── sarreflectivitytargetmap.png
│
└── sarblackdiagram.png
```

---

## 11. How to Run the Project

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the downloaded project directory.
4. Open the main MATLAB script.
5. Execute the script to perform SAR simulation, signal processing, reconstruction and visualisation.

Run using:

```matlab
run('main.m')
```

---

## 12. Author

**Pavithra K**

Electronics and Communication Engineering

---

*Exploring radar imaging through Digital Signal Processing and MATLAB-based Synthetic Aperture Radar reconstruction.*
