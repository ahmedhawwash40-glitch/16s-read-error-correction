# Sequencing-error correction in 16S reads

Work done for the Egyptian Bioinformatics Workshop 2026 Kaggle competition (Nile University, with PROTEINEA), December 2026.

`notebook.ipynb` is the entry as submitted, without its cell outputs: the Kaggle API returns source only, and the run and its outputs stay on Kaggle.

## The task

Call sequencing errors in 16S reads and score them by F1 against a held-out truth set, working from per-base quality scores and the paired read.

## What was tried, and what it taught

The first approaches carried almost no signal. A model fitted on the training reads did not hold up when it met the test set, and a simpler quality-threshold rule did no better. Per-base quality scores and agreement between the paired reads were not enough to identify errors on their own.

The scoring also depends on per-sequence read counts, which is a different problem from per-read error calling: it needs abundance estimates rather than a classifier over bases. A model that ignores abundance cannot do well on that half, which is where this entry fell short.

## The method in the notebook

The entry works from the released files alone. It rebuilds the evaluation's own logic from the released columns, then merges reads in abundance order, masking the positions where a read differs from its closest more-abundant parent. The method is deterministic and has no fitted parameters, so there is nothing to transfer between the training and the evaluation set.

## Data

The competition data is not included here and is not ours to redistribute: no quality files, no count tables, no submission file, no FASTA.

## Notes

Solo entry. Every feature the notebook uses is listed against the released column it comes from, so the method can be read without the data.
