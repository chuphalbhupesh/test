# Compute Power Checker for Binder

This repository contains a Jupyter notebook to check compute resources available in Binder environments.

## Launch on Binder

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/YOUR_USERNAME/YOUR_REPO_NAME/HEAD)

## Features

- CPU information (cores, usage)
- RAM information (total, available, used)
- GPU detection (NVIDIA, PyTorch CUDA, TensorFlow)
- System information
- Quick performance benchmark
- Memory allocation test

## Usage

1. Click the Binder badge above
2. Wait for the environment to build
3. Open `compute_check.ipynb`
4. Run all cells to see your compute resources

## Requirements

- psutil
- numpy
- ipython
- notebook

## Note

Binder environments typically:
- Have 2 CPU cores
- Have 2-4 GB RAM
- Do NOT have GPU access (unless using GPU-enabled Binder)
- Have limited disk space (10-15 GB)

This notebook helps you understand exactly what resources your specific Binder session has!