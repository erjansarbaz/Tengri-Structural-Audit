# 🦠 TENGRI VIRAL & SYNTHETIC CONSTRUCT ATLAS
### Deterministic GC-Divergence Profiling: Natural Variance vs. Engineered Uniformity

This atlas demonstrates the ability of the TSA Engine to detect statistical compositional gradients in viral and synthetic sequences. By applying a deterministic GC-divergence pre-filter (no AI, no training data), we can observe how codon optimization alters the local compositional landscape.

---

## 🔬 The Experiment
We compared two sequences using locked parameters (Window = 200 nt, Step = 50 nt, Threshold = Mean + 3.5σ):

1. **Wild-Type SARS-CoV-2 (Wuhan-Hu-1, NC_045512.2):** The natural viral genome (29,903 nt).
2. **Moderna mRNA-1273 Vaccine (OK120841.1):** The heavily codon-optimized synthetic construct (3,828 nt).

---

## 📊 Key Findings

| Sequence | Length | SCZ Zones Detected | Max Peak DI | Interpretation |
| :--- | :--- | :--- | :--- | :--- |
| **Wild SARS-CoV-2** | 29,903 nt | 4 | 0.080 | **Natural variance.** Isolated divergence peaks correlating with functional domain boundaries (e.g., gene junctions and protease regions). |
| **Moderna Vaccine** | 3,828 nt | 0 | 0.045 | **Engineered uniformity.** Zero zones breaching the threshold; the sequence exhibits a highly stable compositional profile, consistent with codon optimization for translation efficiency. |

---

## 🖼️ Structural Profiles (Visualized)

### 1. Moderna mRNA-1273 (Engineered Uniformity)
**Max DI = 0.045** (Below 3.5σ threshold). The flat profile confirms the success of codon optimization in eliminating sharp compositional gradients.
![Moderna mRNA-1273 Profile](OK120841.1_profile.png)

### 2. Wild-Type SARS-CoV-2 (Natural Variance)
**Max DI = 0.080** (4 zones detected). The structural "fault lines" align with known functional domains, demonstrating the engine's ability to flag natural genomic boundaries without prior annotation.
![Wild-Type SARS-CoV-2 Profile](NC_045512.2_profile.png)

---

## 🛠️ How to Reproduce
The engine is fully open-source. You can audit your own viral or synthetic sequences locally.

```bash
# Clone the repository
git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
cd Tengri-Structural-Audit

# Run the audit on your sequence
python tsa_cli.py your_sequence.fasta --out my_audit_report --n-mode mask
