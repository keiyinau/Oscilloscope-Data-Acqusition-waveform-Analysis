# Oscilloscope Data Acquisition and Waveform Analysis Toolkit

This repository contains Jupyter notebooks for acquiring data from a Tektronix MDO34 oscilloscope, processing waveforms, extracting pulse features, detecting coincidences across channels, and analyzing pulse height spectra. The tools are designed for laboratory experiments involving signal detection (e.g., gamma ray detection with Co-60 sources), focusing on noise reduction, pulse characterization, and event correlation.

## Overview

The notebooks provide a modular workflow:
1. **Data Acquisition**: Connect to the oscilloscope, configure settings, measure trigger rates, and capture waveforms.
2. **Waveform Processing**: Clean signals using filtering and smoothing, extract features like time of arrival (ToA), amplitude, and area.
3. **Coincidence Detection**: Identify correlated events across multiple channels.
4. **Pulse Height Analysis**: Compute metrics like Dark Count Rate (DCR) and Cross-talk Probability (pCT) from trigger rate data.

Dependencies:
- Python 3.10+ (tested with 3.10.18 and 3.10.19)
- Libraries: `numpy`, `matplotlib`, `pandas`, `scipy`, `pyvisa`, `mplhep`, `collections` (standard library)
- Hardware: Tektronix MDO34 oscilloscope (via USB or Ethernet; requires PyVISA-py backend for Linux compatibility without NI-VISA).

Installation:
```bash
pip install numpy matplotlib pandas scipy pyvisa mplhep