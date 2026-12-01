
<div align="center">

# PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments



Affiliation

[![arXiv](https://img.shields.io/badge/arXiv-Paper-b31b1b.svg)](https://arxiv.org/abs/XXXX.XXXXX)
![Code](https://img.shields.io/badge/Code-Coming%20Soon-blue)
![Dataset](https://img.shields.io/badge/Dataset-Coming%20Soon-green)

<img src="assets/teaser.png" width="100%">

</div>

## Overview

PersistGS is an online Gaussian mapping framework 
that jointly handles transient dynamic disturbances 
and persistent scene changes in evolving environments.

By integrating change and motion detection on incoming 
RGB-D observations, PersistGS filters out transient 
disturbances while incorporating persistent scene changes 
to maintain an up-to-date static 3D Gaussian map. 
An offline refinement stage further improves reconstruction 
quality by leveraging valid multi-frame observations.

## News

- **2026.12** — Our paper is available on arXiv!

## Method

<p align="center">
  <img src="assets/framework.png" width="100%">
</p>

## FluxScene Dataset

We introduce **FluxScene**, a new benchmark for online 
Gaussian mapping in changing environments, featuring both 
transient dynamic disturbances and persistent scene changes 
in continuous RGB-D observations.

<p align="center">
  <img src="assets/dataset.png" width="100%">
</p>

## Release Plan

- [x] Paper
- [ ] Source code
- [ ] FluxScene dataset
- [ ] Installation and usage instructions

The source code and dataset will be released upon 
paper acceptance.

## Citation

If you find our work useful, please consider citing:

```bibtex
@article{persistgs2026,
  title   = {Your Full Paper Title},
  author  = {Author 1 and Author 2 and Author 3},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```


