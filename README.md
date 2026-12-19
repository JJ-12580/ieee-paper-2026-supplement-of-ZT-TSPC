# Supplementary Materials for ZT-TSPC

This repository provides the supplementary experimental materials for the paper:

**"A Zero-Trust-Based Trajectory Segmentation and Privacy-Preserving Collaboration Scheme for the IoV"**

The repository contains the experimental implementations of the proposed ZT-TSPC scheme and baseline methods, together with the experimental data and statistical results reported in the paper.

## 1. Repository Contents

The repository is organized into the following compressed archives:

| File | Description |
|---|---|
| `ZT-TSPC.zip` | Experimental implementation and related results of the proposed ZT-TSPC scheme. |
| `DP-VEC.zip` | Experimental implementation and related results of the DP-VEC baseline. |
| `TSPO-SAC(LATPA).zip` | Experimental implementation and related results of the TSPO-SAC baseline. |
| `OTEET(FTDOD).zip` | Experimental implementation and related results of the OTEET baseline. |
| `Main Experiment.rar` | Experimental data and statistical results for the main performance evaluation. |
| `Ablation Experiment.rar` | Experimental implementations and results for the ablation study. |

## 2. Experimental Setup

The experiments were conducted using a coupled simulation environment consisting of:

- OMNeT++ 5.6.2
- SUMO 1.8.0
- Veins 5.2

The road network was generated from OpenStreetMap data and covered a 1.2 km × 1.2 km area near Zhongguancun, Beijing. The T-Drive taxi trajectory dataset was used to construct vehicle mobility profiles.

The main simulation parameters, wireless communication settings, and experimental configurations are provided in the corresponding experimental materials.

## 3. Experimental Evaluation

The experiments evaluate the proposed scheme and baseline methods in terms of the following performance metrics:

- Task success rate
- Average response delay
- Average energy consumption
- Malicious-node selection rate
- Single-collaborator privacy exposure

The main experiments investigate the performance of different collaboration schemes under varying vehicle densities and network conditions. The ablation experiments further examine the contributions of individual components of the proposed scheme.

Each experimental configuration was evaluated over 30 independent runs using random seeds numbered from 1 to 30.

## 4. Experimental Data

Both original experimental outputs and processed statistical results are included in the corresponding archives.

- **Raw experimental results:** Original outputs generated during individual simulation runs.
- **Statistical results:** Processed and aggregated data used for performance comparison and figure generation.

These materials are provided to facilitate result verification and further experimental analysis.

## 5. Reproducibility

To inspect or reproduce the experiments, download and extract the corresponding `.rar` archives.

The proposed method, baseline implementations, and experimental configurations are provided in their respective archives. The main experiment and ablation experiment archives contain the corresponding evaluation materials.

Please refer to the configuration files and execution scripts included in each archive for experiment-specific instructions.
