<div align="center">

# SCAD-THC3

**Statistical Code Anomaly Detection for UTF-8 source code and documentation.**

[![License](https://img.shields.io/github/license/DHEERXJ/scad-thc3?style=flat-square)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square)

*1st runner-up, T-Hub HackFest 2023*

</div>

---

## Overview

SCAD-THC3 flags anomalous content in source files and documentation by modelling the statistical distribution of UTF-8 encoded text and detecting deviations from it. Anomalies such as obfuscated payloads, injected binary-like blobs or hidden-character tricks stand out against a file's expected character distribution.

## How It Works

```mermaid
flowchart LR
    A[Input files] --> B[UTF-8 decode & normalise]
    B --> C[Vectorised feature extraction]
    C --> D[Baseline distribution]
    D --> E{Deviation beyond CLT-derived threshold?}
    E -->|yes| F[Flag as anomaly]
    E -->|no| G[Pass]
```

- Statistical modelling grounded in the Central Limit Theorem
- Vectorised computation and multithreaded scanning
- ~40% inference-speed improvement over the baseline implementation *(self-reported benchmark)*

## Getting Started

```bash
git clone https://github.com/DHEERXJ/scad-thc3.git
cd scad-thc3
pip install -r requirements.txt
python -m scad --path ./your/repo
```

> Replace the module and command above with the real entry point once the code is in the repository.

## Roadmap

- [ ] Publish as a pip package
- [ ] Configurable thresholds and per-language baselines
- [ ] GitHub Action for scanning pull requests
- [ ] Benchmark suite with reproducible results

## Contributing

Issues and pull requests are welcome. Please open an issue to discuss significant changes first.

## License

MIT. See [LICENSE](LICENSE).
