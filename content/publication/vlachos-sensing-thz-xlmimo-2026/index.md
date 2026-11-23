---
title: "Sensing-Aided ADMM for XL-MIMO Channel Estimation at the THz Frequency Band"
date: 2026-06-13
publishDate: 2026-06-13
authors: ['Vlachos, E.', 'Alexandropoulos, G. C.']
publication_types: ["1"]
abstract: "Accepted at the First Annual Integrated Sensing and Communication Conference (IEEE ISAC 2026), Lisbon, Portugal, 15-18 November 2026. Author accepted manuscript.Terahertz (THz) extremely large (XL) multiple-input multiple-output (MIMO) systems are well suited to the integrated sensing and communications (ISAC) paradigm, but their ultra-wide bandwidth introduces dual-wideband fading: simultaneous spatial beam squint and temporal multipath spread that couple angle and delay estimation across all transmit-receive antenna pairs. This paper proposes a sensing-aided channel estimator in which the base station's monostatic radar supplies the departure angles and the path delays. With these angles, each receive antenna estimates only a few path gains instead of its full channel row, so short pilots suffice. An alternating direction method of multipliers (ADMM) algorithm estimates these gains under a beamspace sparsity prior, while a per-path matched filter recovers the delay support, which constitutes a sensing output at no additional pilot overhead. A pilot-based angle refinement keeps the cost of radar-grade angle errors to a few dB. Simulations show that the method approaches the Cramér-Rao bound, that sparse-recovery baselines remain far behind even when the pilots make the full channel identifiable, and that the radar must deliver accurate angles, while rough path delays are enough.This research was funded by the European Union under Horizon Europe Grant Agreement 101187121 and Grant Agreement 101139130."
featured: false
publication: "*2026 IEEE 1st Annual Integrated Sensing and Communication Conference (ISAC)*"
tags: ["Research", "ISAC", "THz", "XL-MIMO", "Channel Estimation", "ADMM", "6G"]
research: ["channel-estimation"]
projects: ["eusome"]
url_pdf: "paper.pdf"
url_slides: "slides.pdf"
links:
  - name: Zenodo
    url: "https://doi.org/10.5281/zenodo.24404974"
---

## Key Contributions

- **Radar angles shrink the problem**: The base station's monostatic radar supplies the departure angles and the path delays. With these angles each receive antenna estimates only a few path gains instead of its full channel row, so short pilots suffice.
- **ADMM with a beamspace sparsity prior**: An ADMM algorithm estimates the path gains, while a per-path matched filter recovers the delay support. The delay support is a sensing output at no additional pilot overhead.
- **Robust to radar errors**: A pilot-based angle refinement keeps the cost of radar-grade angle errors to a few dB. The estimator approaches the Cramér-Rao bound, and sparse-recovery baselines remain far behind even when the pilots make the full channel identifiable.
