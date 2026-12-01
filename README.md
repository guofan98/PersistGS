<div align="center">
  
# PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments

![arXiv](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b.svg)
![Code](https://img.shields.io/badge/Code-Coming%20Soon-blue)
![Dataset](https://img.shields.io/badge/Dataset-Coming%20Soon-green)

</div>

## Release Plan

- [ ] Paper
- [ ] Source code
- [ ] FluxScene dataset
- [ ] Installation and usage instructions

The source code and dataset will be released upon 
paper acceptance.

## Overview

PersistGS is a Gaussian mapping framework for environments with both transient motion and persistent scene changes. It uses change and motion cues from continuous RGB-D observations to keep a static Gaussian map up to date, then refines the map with valid observations across frames.
Dynamic objects may briefly obstruct a scene, while moved or newly placed objects can change it permanently. An up-to-date map must distinguish these cases.

![Motivation: transient motion and persistent scene changes](assets/motivation.png)

## Method

PersistGS detects change and motion, updates Gaussians in persistent change regions, and performs offline refinement with valid multi-frame observations.

![PersistGS framework overview](assets/overview.png)

## Qualitative Results

Comparison on FluxScene scenes. The columns show the input, competing methods, PersistGS, and ground truth.

![FluxScene qualitative comparison](assets/FluxScene_row5_grid.png)

## FluxScene Dataset

FluxScene contains RGB-D sequences with transient disturbances and persistent scene changes, together with ground-truth views of the latest static scene.

![FluxScene dataset examples](assets/dataset.png)

## Demo Videos

Click a preview to open the full-resolution MP4. The animated previews are compressed for quick viewing.


| Demo 1 |
| :---: |
| [![Demo 1 preview](assets/video01.gif)](assets/video01.mp4) |
| [Download MP4](assets/video01.mp4) |

| Demo 2 |
| :---: |
| [![Demo 2 preview](assets/video02.gif)](assets/video02.mp4) |
| [Download MP4](assets/video02.mp4) |

| Demo 3 |
| :---: |
| [![Demo 3 preview](assets/video03.gif)](assets/video03.mp4) |
| [Download MP4](assets/video03.mp4) |

| Demo 4 |
| :---: |
| [![Demo 4 preview](assets/video04.gif)](assets/video04.mp4) |
| [Download MP4](assets/video04.mp4) |

| Demo 5 |
| :---: |
| [![Demo 5 preview](assets/video05.gif)](assets/video05.mp4) |
| [Download MP4](assets/video05.mp4) |

