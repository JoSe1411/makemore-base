# makemore (Indian Names)

Building a character-level name generator from scratch in PyTorch, trained on ~6,400 names from `Indian_Names.csv`.

Based on Karpathy's makemore, with a couple of extras planned on top: a name perplexity/novelty scorer and a 2D character embedding plot.

## Setup

Uses `uv` for dependencies:

```bash
uv sync
```

## Progress

- [x] Data cleaning & character vocabulary (`stoi` / `itos`, 27 tokens) in `test.ipynb`
- [x] Count-based bigram model + name sampling
- [ ] Neural bigram model (gradient descent)
- [ ] Bengio-style MLP (`block_size = 3`, train/dev/test split)
- [ ] Novelty filter + name perplexity scorer
- [ ] 2D character embedding map
