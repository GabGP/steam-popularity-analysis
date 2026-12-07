<h1 align="center">What Makes a Steam Game Popular?</h1>

<p align="center">
  <strong>A look at 100,000+ games on Steam to find which traits go with more players.</strong><br>
  A statistics project that predicts how many reviews a game gets, and explains which traits matter and by how much.
</p>

<p align="center">
  <img src="docs/media/what-drives-popularity.png" width="820" alt="Bar chart of how each trait changes a game's number of reviews when everything else is equal: having a Metacritic score +232%, age-restricted +150%, online co-op +106%, free to play +80%, press quotes +74%, twice as many DLCs +60%, one more year on the store +31%, twice as many languages +26%; self-published -20%, runs on Linux -22%, VR only -25%, casual genre -29%, content notes -32%, Family Sharing -36%">
</p>

---

## Key findings

The number of reviews is used as a stand-in for popularity. Comparing games that are alike in everything else:

- **Visibility goes with popularity.** Games with a Metacritic score have about 3.3× as many reviews, and quoting the press on the store page goes with 74% more.
- **Time and content add up.** Each extra year on the store adds about 31%, and twice as many DLCs goes with 60% more reviews.
- **Reach helps.** Twice as many languages goes with 26% more reviews; online co-op roughly doubles them.
- **Some traits go the other way**, like casual games and self-published titles.

These are associations, not causes. Big games attract critics, and popular games release more DLC, not only the other way around.

**How well it predicts:** the easy-to-explain linear model accounts for about half of the differences between games. Giving it a curve for a game's age and the track record of its developer and publisher raises that to 0.60, and it stays easy to explain. More complex models predict better still, but no longer say why:

| Model | Share of the variation it explains (R², test set) |
| :--- | :---: |
| Linear regression (39 traits) | 0.505 |
| Linear regression with age curve and studio track record | 0.602 |
| Gradient Boosting | 0.637 |
| Kumo Tabular (NVIDIA) | 0.695 |

---

## How it works

1. **Data:** the [Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) by Martin Bustos Roman (Kaggle, version 55), with 125,855 games.
2. **Cleaning:** games with no activity at all are removed, leaving 101,276. Missing values are filled in, and new traits are built from the raw columns: age, genres, store features, number of languages, DLCs, screenshots and more.
3. **Popularity measure:** the number of reviews, on a log scale, because a handful of hits have millions while most games have a few.
4. **Choosing traits:** 50 candidates are narrowed to 39 by adding and removing them one at a time (forward and backward selection, which agree).
5. **Testing:** the model is fit on 70% of the games and checked on the other 30%, plus 10-fold cross-validation. Train and test errors match, so it isn't memorising the data.
6. **Comparing:** Ridge, Lasso, Random Forest, Gradient Boosting and NVIDIA's Kumo Tabular are tried for comparison.
7. **Improving:** the linear model gets a curve for a game's age instead of a straight line, plus how the developer's and publisher's earlier games did. It is still a linear regression with p-values.

The full report, written in Spanish, is [`Steam_Popularity_Analysis.html`](Steam_Popularity_Analysis.html). GitHub shows HTML files as code, so download it and open it in a browser. Its source is [`Steam_Popularity_Analysis.ipynb`](Steam_Popularity_Analysis.ipynb).

---

## Run it

You need [uv](https://docs.astral.sh/uv/getting-started/installation/), which also installs Python 3.12.

```bash
git clone https://github.com/GabGP/steam-popularity-analysis.git
cd steam-popularity-analysis
uv sync
uv run jupyter lab
```

Open `Steam_Popularity_Analysis.ipynb` and run all cells. The dataset downloads automatically with `kagglehub` the first time. VS Code works too: pick `.venv` as the kernel.

The report was run on Google Colab with a T4 GPU. `kagglehub` downloads the latest version of the dataset, and the report used version 55, so a newer version gives slightly different numbers.

**Optional, the Kumo Tabular section (8.3):** it needs an NVIDIA GPU with a driver that supports CUDA 13. Install it with `uv sync --group kumo`, and keep using `--group kumo` on every later sync, since a plain `uv sync` removes PyTorch. The first run downloads the model weights from Hugging Face. Skip the section's `%pip` cell: it installs Kumo on Colab only. Without the `kumo` group, running all cells stops at section 8.3, where `import torch` fails; run the cell in section 9.4 by hand after that.

**Notes**

- Notebook outputs are stripped before each commit with `nbstripout`, so run the notebook to see tables and charts. To turn it on in a fresh clone: `uv run nbstripout --install`.
- `pyproject.toml` sets `system-certs = true` because on some networks uv can't verify PyPI's certificates with its bundled ones.

---

Made by Edgar Cordón, Gabriel García ([@GabGP](https://github.com/GabGP)), Jennifer Morales and Derek Tortóla for Operations Research 2 (Investigación de Operaciones 2) at Universidad Galileo, November 2026.
