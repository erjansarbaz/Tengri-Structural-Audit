# 🚀 QUICKSTART: How to run TSA in 2 minutes

Welcome! This repository contains the engine, datasets, and Atlases for the Tengri Structural Audit (TSA).

If you want to see how it works on your own data, follow these 3 simple steps.

## Step 1: Install dependencies

You need Python 3.8+ and a few standard libraries.

    pip install numpy pandas matplotlib

## Step 2: Run the engine

You can run the audit on any FASTA file. For example, if you have a viral or genomic sequence:

    python tsa_cli.py your_sequence.fasta --out my_audit_report --n-mode mask

*(Note: `--n-mode mask` is the default behavior in v5 to prevent boundary artifacts around assembly gaps.)*

## Step 3: Check your results

The engine will create a folder `my_first_audit/` containing:

- `*_profile.png` — The visual graph (look for the red dots indicating peak divergence).
- `*_summary.json` — The summary metrics (total zones, max DI, N-fraction).
- `*_windows.csv` — Raw data for every sliding window.

## 📚 Where to find the Atlases?

- **Human Chromosomes:** See [ATLAS.md](ATLAS.md)
- **Virus vs. Synthetic Construct:** See [VIRAL_ATLAS.md](VIRAL_ATLAS.md)

## 🐛 Found a bug or have a question?

Please open an [Issue](https://github.com/erjansarbaz/Tengri-Structural-Audit/issues). The engine is actively maintained, and we welcome feedback from the community!
