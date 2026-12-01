# 🧬 Tengri Structural Audit (TSA Engine v2.0.0)
### Deterministic GC-Divergence Profiler for Genomic Assembly Audits

This repository contains the open-source engine, datasets, and Atlases for the Tengri Structural Audit.

TSA is a lightweight, deterministic pre-filter designed for rapid quality control of genomic assemblies. Operating at **~100 Mnt/s on a standard CPU**, it scans massive genomes to identify Statistical Divergence Zones (SDZ) — regions with sharp GC-composition gradients. These zones frequently correlate with assembly gaps (N-blocks), tandem repeats, and structurally complex regions, providing a fast, reproducible baseline before applying heavy probabilistic models.

---

## 📊 The Atlases
- **[Human Structural Atlas](ATLAS.md)**: Standardized audits of Chromosomes 1, 6, 9, 19, and 21 (GRCh38.p14).
- **[Viral & Synthetic Construct Atlas](VIRAL_ATLAS.md)**: Comparative analysis of natural variance vs. engineered uniformity (e.g., Wild SARS-CoV-2 vs. Moderna mRNA-1273).

---

## 🚀 Quick Start
You don't need Docker or external servers. The engine runs locally in seconds. 

```bash
# 1. Clone the repository
git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
cd Tengri-Structural-Audit

# 2. Run the audit on your own FASTA file (N-masking enabled by default in v5)
python tsa_cli.py your_genome.fasta --out my_audit_report
