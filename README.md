# PredictAI

An end-to-end machine learning project, built one episode at a time: from raw data to a model running on AWS.

Each episode of the YouTube series has a Git tag that holds the code exactly as it stands at the end of that episode.

## Episodes

| # | Episode | Tag | Video |
|---|---------|-----|-------|
| 1 | The problem, the data and data leakage | `ep-01` | [link] |
| 2 | First model, class imbalance and the right metric | `ep-02` | coming soon |

## Run episode 1

```bash
git clone https://github.com/omarhatem44/predictai.git
cd predictai
git checkout ep-01
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Then open `notebooks/01_problem_data_leakage.ipynb` and run the cells in order.

Tested with Python 3.13. The versions in `requirements.txt` are pinned so your numbers match the video.

## Project structure

```
predictai/
├── data/            the AI4I 2020 dataset and its source
├── notebooks/       one notebook per episode
├── requirements.txt
└── README.md
```

## Dataset

AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository, https://doi.org/10.24432/C5HS5C. It is synthetic data that reflects real predictive maintenance data. Licensed under CC BY 4.0. See [data/README.md](data/README.md).

## License

Code: MIT, see [LICENSE](LICENSE). Dataset: CC BY 4.0, by its authors.
