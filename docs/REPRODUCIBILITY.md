# Reproducibility Notes

## What is included

The repository includes source code, unit tests, aggregate evaluation tables, confusion matrices, project documentation, the final report, and the presentation.

## What is excluded

Memotion 3 images and labels, downloaded model weights, feature caches, checkpoints, raw prediction exports, and individual meme error examples are not published. Obtain data directly from the dataset owners and comply with their terms.

## Expected environment

- Python 3.9 or newer
- Apple Silicon with MPS is supported; CPU fallback also works
- `requirements.txt` contains the project dependencies

## Quick validation

```bash
python -m unittest discover -s tests -v
```

For full feature generation and training, use the commands in the main README after the dataset has been installed locally.
