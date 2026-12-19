# Sequencing-error correction in 16S reads

Kaggle entry for the 8th Egyptian Bioinformatics Workshop hackathon (Nile University, with PROTEINEA), December 2026.

## The task

Call sequencing errors in 16S reads and score them by F1 against a held-out truth set, working from per-base quality scores and the paired read.

## What I tried

- A per-base error model trained on the provided training reads. It scored about 0.53 locally and 0.13 on the public leaderboard, so the local signal did not transfer.
- A simpler quality-threshold rule. It scored 0.07.

Quality scores and agreement between the paired reads carried almost no signal on the test set, which is the main thing this entry learned.

## Where the problem actually points

The scoring also depends on per-sequence read counts, which is a different problem from per-read error calling: it needs abundance estimates rather than a classifier over bases. A model that ignores abundance cannot do well on that half.

## Notes

Solo entry. The working code lives in the Kaggle notebook rather than here; this repository holds the write-up.
