# Homology Modelling

This repository contains a homology modelling workflow for predicting the 3D structure of a target protein sequence using the MODELLER software package.

The project uses the experimentally solved structure `4nqa.pdb` as the template and the target sequence `yd1` provided in `Query.pir`. The workflow includes target-template alignment, model generation, DOPE-based model evaluation, and visual comparison of energy profiles between the template and predicted model.

---

## Project Overview

Homology modelling, also known as comparative protein modelling, is a computational method used to predict the three-dimensional structure of a protein based on its similarity to a known protein structure.

In this project, a target protein sequence was modelled using a structurally resolved template. MODELLER was used to align the target sequence to the template, generate multiple candidate models, and assess the quality of the predicted structures using DOPE and GA341 scores.

---

## Repository Contents

```bash
homology-modelling/
│
├── 4nqa.pdb                  # Template protein structure
├── Query.pir                 # Target protein sequence in PIR format
├── align2D.py                # Script for target-template alignment
├── Target-template.ali       # Alignment file in PIR format
├── Target-template.pap       # Alignment output in PAP format
├── build.py                  # Script for building homology models
├── evaluate.py               # Script for DOPE profile evaluation
├── plot_profiles.py          # Script for plotting DOPE energy profiles
├── dope_profile.png          # DOPE profile comparison plot
│
├── yd1.B99990001.pdb         # Predicted model 1
├── yd1.B99990002.pdb         # Predicted model 2
├── yd1.B99990003.pdb         # Predicted model 3
├── yd1.B99990004.pdb         # Predicted model 4
├── yd1.B99990005.pdb         # Predicted model 5
│
├── build.log                 # MODELLER model-building log
├── align2D.log               # Alignment log file
├── evaluate.log              # Evaluation log file
├── plot_profiles.log         # Profile plotting log file
│
├── Template.profile          # DOPE profile for the template
├── yd1.profile               # DOPE profile for the selected model
└── README.md
