# iWrite

An AI model that generates handwritten text (images and PDFs) that looks like my own handwriting.

**Status:** early stage. Research and planning are done; there is no model code in this repo yet.

## Idea

- **Ink only.** The model generates just the pen strokes. Paper, ruled lines, pen colour and PDF layout are added by code afterwards.
- **Word by word.** Words are generated one at a time, then code arranges them into lines and pages.
- **Pretrain, then fine-tune.** The plan is to pretrain a word-level diffusion model on the IAM Handwriting Database, then fine-tune it on a small set of my own handwriting scans.
- The model and training approach are not final. Candidates under consideration are WordStylist, One-DM and DiffusionPen.

## Data (not included)

This repo contains no datasets, scans or model weights.

Training uses the [IAM Handwriting Database](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database), which is free for **non-commercial research use** after registration. If you use it, cite:

> U. Marti and H. Bunke. The IAM-database: an English sentence database for offline handwriting recognition. *International Journal on Document Analysis and Recognition*, 5:39-46, 2002.

Put the data in `data/`. That folder is git-ignored.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## License

No license has been chosen yet, so all rights are reserved by default.
