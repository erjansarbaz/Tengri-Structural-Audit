# 🧬 Tengri Structural Audit (TSA Engine v2.0.0)

TSA is a small, deterministic profiler of GC-composition divergence. For each position it compares the GC content of the window ahead with the window behind (DI = 0.5·|ΔGC|), masks ambiguous bases (N), flags statistical outliers (mean + 3.5σ) and merges them into Statistical Divergence Zones (SDZ). Speed: 123 Mnt/s (single core, measured by test_core.py).

**What TSA is not.** It is not a proxy for RNA folding energy (correlation with ViennaRNA window-to-window |ΔMFE|: r = 0.18 on SARS-CoV-2). In our test it adds no information over plain GC features for predicting hard-to-map regions (GIAB segmental duplications, low mappability, tandem repeats; five human chromosomes; ΔAUC between −0.001 and +0.004; the decision rule was fixed before the run). Tandem repeats appear as low-DI regions, not as peaks. Earlier records (Zenodo v1–v4) reported an enrichment of zones at assembly gaps; that was an artifact of encoding N as zero weight and has been withdrawn (see Zenodo v5).

---

## 📊 The Atlases

- **[Human Structural Atlas](ATLAS.md)**: Standardized audits of Chromosomes 1, 6, 9, 19, and 21 (GRCh38.p14).
- **[Viral & Synthetic Construct Atlas](VIRAL_ATLAS.md)**: GC-divergence profiles of viral and synthetic sequences. Note: direct comparison between sequences of different lengths is not statistically valid (see VIRAL_ATLAS.md).

---

## 🚀 Quick Start

You don't need Docker or external servers. The engine runs locally in seconds.

    # 1. Clone the repository
    git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
    cd Tengri-Structural-Audit

    # 2. Run the audit on your own FASTA file (N-masking enabled by default)
    python tsa_cli.py your_genome.fasta --out my_audit_report

---

## 📦 Releases & Data

- Engine release: **v2.0.0** (N-masking by default, corrected pipeline)
- Corrected Zenodo record (v5, with control on random DNA and unit tests): https://doi.org/10.5281/zenodo.24244981
- Framework datasets: https://doi.org/10.5281/zenodo.21203626

---

## 🤖 AI disclosure

Parts of the code and documentation were written with AI assistance (Anthropic Claude). The questions, test design decisions, execution and conclusions are reviewed and owned by the author.

---

If you find a flaw, open an issue.
