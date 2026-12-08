# 🦠 TENGRI VIRAL & SYNTHETIC CONSTRUCT ATLAS

Deterministic GC-Divergence Profiling of viral and synthetic sequences.

This atlas shows GC-divergence profiles of viral and synthetic sequences. Note: direct comparison between sequences of different lengths is not statistically valid.

---

## 🔬 The Experiment

We profiled two sequences using locked parameters (Window = 200 nt, Step = 50 nt, Threshold = Mean + 3.5σ):

- **Wild-Type SARS-CoV-2 (Wuhan-Hu-1, NC_045512.2)**: The natural viral genome (29,903 nt).
- **mRNA-1273 construct (OK120841.1)**: The synthetic construct (3,828 nt).

---

## 📊 Key Findings

| Sequence | Length | SDZ Zones Detected | Max Peak DI | σ(DI) |
| --- | --- | --- | --- | --- |
| Wild-type SARS-CoV-2 (NC_045512.2) | 29,903 nt | 4 | 0.0800 | 0.0140 |
| mRNA-1273 construct (OK120841.1) | 3,828 nt | 0 | 0.0450 | 0.0108 |

These two rows are not directly comparable: the lengths differ eightfold. Over the spike-coding region of the wild genome alone (about the same length and the same protein) the profile is just as quiet: no zones, max DI 0.0475 versus 0.0450 for the construct (σ 0.0135 versus 0.0108). In 25% of equal-length stretches of the wild genome the maximum DI is as low as the construct's, and zero zones is the expected outcome (about 56%) at this length. We therefore make no claim that codon optimization flattens the compositional profile; with about 17 independent windows per sequence the data cannot tell.

The four wild-genome zones lie at about nt 1,600; 13,550; 27,150–27,200; and 28,300. Three of the four are within 250 nt of an annotated gene or protein boundary, which random placement would produce about 15% of the time [annotation coordinates quoted from memory: verify against NC_045512.2]. None overlaps the 3CL protease (nsp5) region. The zone near nt 13,550 is next to the programmed −1 frameshift element; with four zones this is a hypothesis, not a validation.

---

## 🖼️ Structural Profiles (Visualized)

### 1. mRNA-1273 construct (OK120841.1)

Max DI = 0.045 (below 3.5σ threshold). Zero zones detected.

![Moderna mRNA-1273 Profile](OK120841.1_profile.png)

### 2. Wild-Type SARS-CoV-2 (NC_045512.2)

Max DI = 0.080 (4 zones detected).

![Wild-Type SARS-CoV-2 Profile](NC_045512.2_profile.png)

---

## 🛠️ How to Reproduce

The engine is fully open-source. You can audit your own sequences locally.

    # Clone the repository
    git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
    cd Tengri-Structural-Audit

    # Run the audit on your sequence
    python tsa_cli.py your_sequence.fasta --out my_audit_report --n-mode mask
