<p align="center">
  <img src="cover.png" alt="3D Airway Segmentation from Chest CT cover" width="100%">
</p>

<h1 align="center">3D Airway Segmentation from Chest CT</h1>

<p align="center">
![Language](https://img.shields.io/badge/Language-3D%20Slicer-blue)
![GitHub stars](https://img.shields.io/github/stars/zanydruid6/3D-Airway-Segmentation-from-Chest-CT?style=social)
![GitHub forks](https://img.shields.io/github/forks/zanydruid6/3D-Airway-Segmentation-from-Chest-CT?style=social)
![Last commit](https://img.shields.io/github/last-commit/zanydruid6/3D-Airway-Segmentation-from-Chest-CT)
</p>

<p align="center">
  <strong>By Hafizur Rahman Chowdhury</strong> &middot; <a href="https://github.com/zanydruid6/3D-Airway-Segmentation-from-Chest-CT">github.com/zanydruid6/3D-Airway-Segmentation-from-Chest-CT</a>
</p>

---

## Overview

An efficient workflow for extracting and visualising a patient-specific 3D model of the human tracheobronchial tree from standard chest CT scans using semi-automatic segmentation in **3D Slicer**.

The project isolates primary airway anatomy from surrounding lung tissue by leveraging air-density Hounsfield Unit (HU) ranges. The final output is a surface-smoothed 3D mesh combined with semi-transparent volume rendering for diagnostic visualisation, surgical planning, and 3D printing applications.

## Features

- **Air-density thresholding** to isolate air voxels in the range -1500 to -350 HU
- **Seeded region growing:** Paint seed points in the trachea, then Fast Marching expands through the connected bronchial tree
- **Clean-up and smoothing** with Scissors and Smoothing for a clean final surface mesh
- **Anatomical context** from Volume Rendering with the CT-Air preset
- **Export** of the final segment as STL or OBJ for 3D modelling, printing, or CFD airflow simulation
- Use cases noted in the original project: bronchoscopy and stent planning, detecting stenosis and obstructions, medical training, and patient consultation

## Tech Stack

| Area | Tools |
|---|---|
| Software | 3D Slicer v4.10 or newer |
| Extension | SegmentEditorExtraEffects (required for Fast Marching) |
| Input data | Chest CT volume (DICOM, NRRD, or NIfTI) |
| Hardware | Standard workstation or laptop, GPU acceleration recommended for volume rendering |
| Modules | Segment Editor (Threshold, Paint, Fast Marching, Scissors, Smoothing), Volume Rendering (CT-Air) |

## How to Run

1. Load the chest CT dataset into **3D Slicer**.
2. Open **Segment Editor**, select **Threshold**, and set the range to -1500 HU to -350 HU.
3. Use **Paint** to place a seed point inside the trachea, then apply **Fast Marching** to grow through the bronchial tree.
4. Use **Scissors** to remove non-target structures and **Smoothing** to refine the mesh.
5. Enable **Volume Rendering** with the **CT-Air** preset for anatomical context.
6. Export the segment as STL or OBJ if needed.

## Repository Contents

- `3D Airway Segmentation From Chest CT` - project data folder
- `README.md` - project documentation

## Author

**Hafizur Rahman Chowdhury**
Medical Physics and Biomedical Instrumentation, Tampere University
GitHub: [@zanydruid6](https://github.com/zanydruid6)

## Disclaimer

This project is for educational and research purposes only. It is not a medical device and must not be used for clinical diagnosis, treatment, or patient care decisions. Always validate results with qualified professionals and appropriate clinical tools.
