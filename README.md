# GeoResNet-MLP-OAM-PCF

Official code repository for **GeoResNet-MLP-OAM-PCF: A Geometry-Aware Framework for Multi-Property Forward Prediction and Bounded Inverse Design of OAM-Supporting Ring-Core Photonic Crystal Fibers**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ImSajeeb/GeoResNet-MLP-OAM-PCF/blob/main/GeoResNet_MLP_OAM_PCF.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Overview

This repository provides a self-contained notebook implementation for geometry-aware forward surrogate modeling and bounded inverse design of Orbital Angular Momentum (OAM) supporting ring-core Photonic Crystal Fibers (PCFs):

- **Geometry-Grouped Splitting:** Uses `GroupShuffleSplit` on `geom_id` to prevent structural data leakage across training, validation, and test partitions.
- **Leak-Free Preprocessing:** Fits scalers and encoders strictly on the training set before transforming validation and test data.
- **Multi-Property Surrogate (`GeoResNet-MLP`):** Predicts target optical and modal properties with validation-checkpoint selection and physical consistency checks.
- **Bounded Inverse Design:** Identifies fabrication-feasible ring-core PCF geometries matching target optical specifications.

## Authors

- **Md. Sajeeb Khan**, **Md. Anowar Kabir** *(Corresponding Author)*, **Syed Nazmul Islam Ramim**, **Papon Bishwas**, **S. M. Rohanul Islam**, **Sikder Moynul Hasan**, **Md. Mehedi Hassan**

## Dataset

The simulation dataset (`oam_pcf_quadratic_dispersion_final.xlsx`) is available on Mendeley Data:

- **Mendeley Data:** [https://data.mendeley.com/datasets/543pbywcbf/1](https://data.mendeley.com/datasets/543pbywcbf/1)

Download the dataset file from Mendeley Data and place it in your working directory (or upload it when prompted in Google Colab).

## Repository Structure

```text
GeoResNet-MLP-OAM-PCF/
├── README.md
├── LICENSE
├── requirements.txt
└── GeoResNet_MLP_OAM_PCF.ipynb
