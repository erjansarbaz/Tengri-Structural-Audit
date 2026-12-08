# 🧬 TENGRI STRUCTURAL ATLAS (TSA Engine v2.0.0)

TSA is a small, deterministic profiler of GC-composition divergence. For each position it compares the GC content of the window ahead with the window behind (DI = 0.5·|ΔGC|), masks ambiguous bases (N), flags statistical outliers (mean + 3.5σ) and merges them into Statistical Divergence Zones (SDZ). Speed: 123 Mnt/s (single core, measured by test_core.py).

**What TSA is not.** It is not a proxy for RNA folding energy (correlation with ViennaRNA window-to-window |ΔMFE|: r = 0.18 on SARS-CoV-2). In our test it adds no information over plain GC features for predicting hard-to-map regions (GIAB segmental duplications, low mappability, tandem repeats; five human chromosomes; ΔAUC between −0.001 and +0.004; the decision rule was fixed before the run). Tandem repeats appear as low-DI regions, not as peaks. Earlier records (Zenodo v1–v4) reported an enrichment of zones at assembly gaps; that was an artifact of encoding N as zero weight and has been withdrawn (see Zenodo v5).

---

## 📊 Standardized Audit Summary

Audits were performed using two parameter sets. Ambiguous N-bases are masked (windows >10% N are excluded).

**High-Resolution Mode:** Window (W) = 200 nt, Step = 50 nt, Threshold = Mean + 3.5σ

| Chromosome | Length (bp) | N-Fraction | SDZ Zones | Max Peak DI |
| --- | --- | --- | --- | --- |
| Chr 1 | 248,956,422 | 7.42% | 20,637 | 0.2850 |
| Chr 6 | 170,805,979 | 0.42% | 14,502 | 0.2400 |
| Chr 9 | 138,394,717 | 12.00% | 11,468 | 0.2600 |

**Standard Mode:** Window (W) = 1000 nt, Step = 500 nt, Threshold = Mean + 3.5σ

| Chromosome | Length (bp) | N-Fraction | SDZ Zones | Max Peak DI |
| --- | --- | --- | --- | --- |
| Chr 19 | 58,617,616 | 0.30% | 686 | 0.2375 |
| Chr 21 | 46,709,983 | 14.18% | 449 | 0.2070 |

Note: Max Peak DI values are rounded to 4 decimal places. Full precision available in Zenodo datasets.

---

## 🖼️ Structural Profiles (Visualized)

### Chromosome 1
Chr 1 Profile (Length: 248.9 Mb · Peak DI = 0.2850)

![Chromosome 1 Profile](tsa_chr1_audit_profile.png)

### Chromosome 6
Chr 6 Profile (Length: 170.8 Mb · Peak DI = 0.2400)

![Chromosome 6 Profile](tsa_chr6_audit_profile.png)

### Chromosome 9
Chr 9 Profile (Length: 138.4 Mb · Peak DI = 0.2600)

![Chromosome 9 Profile](tsa_chr9_audit_profile.png)

### Chromosome 19
Chr 19 Profile (Length: 58.6 Mb · Peak DI = 0.2375)

![Chromosome 19 Profile](NC_000019.10_profile.png)

### Chromosome 21
Chr 21 Profile (Length: 46.7 Mb · Peak DI = 0.2070)

![Chromosome 21 Profile](NC_000021.9_profile.png)

---

## 🛠️ How to Reproduce

The engine is fully open-source and deterministic. You can generate these profiles locally.

    # Clone the repository
    git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
    cd Tengri-Structural-Audit

    # Run the audit on your own FASTA file (N-masking enabled by default)
    python tsa_cli.py your_genome.fasta --out my_audit_report
