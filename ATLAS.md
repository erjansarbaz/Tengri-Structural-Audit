# 🧬 TENGRI STRUCTURAL ATLAS (TSA v2.0.0)
### Deterministic GC-Divergence Profiler for Genomic Assembly Audits

This atlas presents a standardized structural audit of major human autosomes using the TSA Engine.

TSA is a lightweight, deterministic pre-filter designed for rapid quality control of genomic assemblies. Operating at ~100 Mnt/s on a standard CPU, it scans massive genomes to identify Statistical Divergence Zones (SDZ) — regions with sharp GC-composition gradients. These zones frequently correlate with assembly gaps (N-blocks), tandem repeats, and structurally complex regions, providing a fast, reproducible baseline before applying heavy probabilistic models.

---

## 📊 Standardized Audit Summary
Audits were performed using two parameter sets optimized for resolution and scale. Ambiguous N-bases are strictly masked (windows >10% N are excluded from calculations).

**[ High-Resolution Mode: Window (W) = 200 nt, Step = 50 nt, Threshold = Mean + 3.5σ ]**
| Chromosome | Length (bp) | N-Fraction | SDZ Zones Detected | Max Peak DI | Audit File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Chr 1** | 248,956,422 | 7.42% | 20,637 | 0.2850 | [JSON](tsa_chr1_audit_profile.png) |
| **Chr 6** | 170,805,979 | 0.42% | 14,502 | 0.2400 | [JSON](tsa_chr6_audit_profile.png) |
| **Chr 9** | 138,394,717 | 12.00% | 11,468 | 0.2600 | [JSON](tsa_chr9_audit_profile.png) |

**[ Standard Mode (v5): Window (W) = 1000 nt, Step = 500 nt, Threshold = Mean + 3.5σ ]**
| Chromosome | Length (bp) | N-Fraction | SDZ Zones Detected | Max Peak DI | Audit File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Chr 19** | 58,617,616 | 0.30% | 686 | 0.2375 | [Zenodo v5](https://doi.org/10.5281/zenodo.24474070) |
| **Chr 21** | 46,709,983 | 14.18% | 449 | 0.2070 | [Zenodo v5](https://doi.org/10.5281/zenodo.24474070) |

---

## 🖼️ Structural Profiles (Visualized)
Below are the TSA profiles. The red dots indicate the Critical Nodes (peak divergence) that breach the 3.5σ threshold. The signal density correlates with known regions of structural complexity and repeat density.

### Chromosome 1
**Chr 1 Profile** (Length: 248.9 Mb · Peak DI = 0.2850)
![Chromosome 1 Profile](tsa_chr1_audit_profile.png)

### Chromosome 6
**Chr 6 Profile** (Length: 170.8 Mb · Peak DI = 0.2400)
![Chromosome 6 Profile](tsa_chr6_audit_profile.png)

### Chromosome 9
**Chr 9 Profile** (Length: 138.4 Mb · Peak DI = 0.2600)
![Chromosome 9 Profile](tsa_chr9_audit_profile.png)

### Chromosome 19
**Chr 19 Profile** (Length: 58.6 Mb · Peak DI = 0.2375)
![Chromosome 19 Profile](NC_000019.10_profile.png)

### Chromosome 21
**Chr 21 Profile** (Length: 46.7 Mb · Peak DI = 0.2070)
![Chromosome 21 Profile](NC_000021.9_profile.png)

---

## 🛠️ How to Reproduce
The engine is fully open-source and deterministic. You can generate these profiles locally.

```bash
# Clone the repository
git clone https://github.com/erjansarbaz/Tengri-Structural-Audit.git
cd Tengri-Structural-Audit

# Run the audit on your own FASTA file (N-masking enabled by default in v5)
python tsa_cli.py your_genome.fasta --out my_audit_report
