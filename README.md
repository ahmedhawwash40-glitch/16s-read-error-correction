# Sequencing-error correction in 16S reads

Kaggle entry for the 8th Egyptian Bioinformatics Workshop hackathon (Nile University, with PROTEINEA), December 2026.

## The task

Call sequencing errors in 16S reads and score them by F1 against a held-out truth set, working from per-base quality scores and the paired read.

## What the entry learned

The first approaches carried almost no signal. A model fitted on the training reads did not hold up when it met the test set, and a simpler quality-threshold rule did no better. Per-base quality scores and agreement between the paired reads were not enough to identify errors on their own.

The scoring also depends on per-sequence read counts, which is a different problem from per-read error calling: it needs abundance estimates rather than a classifier over bases. A model that ignores abundance cannot do well on that half, which is where this entry fell short.

## Notes

Solo entry. The notebook records what was tried, in order, including the approaches that did not work. The working code lives in the Kaggle notebook rather than here; this repository holds the write-up.
