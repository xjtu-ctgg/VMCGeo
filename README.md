# VMCGeo

Code for **VLM-Guided Multi-Positive Consensus Geo-Localization (VMCGeo)**.

> **Status:** The code is currently being organized and cleaned up, and **will be released soon**.

## Overview

![Overview of VMCGeo](assets/VMCGeo_method.png)

VMCGeo is a cross-view geo-localization framework for drone–satellite image retrieval built around two components:

- **VLM-CSCC (VLM-Guided Cross-View Structural Confounder Curriculum):** Uses a frozen VLM offline to verify visually confusing cross-view hard negatives and organize accepted confounder pairs into contrastive mini-batches during training, without adding inference-time VLM overhead.
- **MC-RW (Multi-Positive Consensus Random Walk):** An inference-only re-ranking method that propagates rank-weighted evidence over a Markov graph of drone images so mutually consistent views reinforce one another.

## Acknowledgements

This codebase builds upon open-source works in cross-view geo-localization, including Sample4Geo, DAC, University-1652, and SUES-200.

## License

This project is released under the [MIT License](LICENSE).
