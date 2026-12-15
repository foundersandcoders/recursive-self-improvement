# Toy self-improvement loop

A small [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) in one Jupyter notebook.

This is the exercise for the second half of the [Recursive Self-improvement](https://learn.foundersandcoders.com/module/360/lesson/1262/exercise/0) workshop at Founders and Coders. The module covers the Darwin Gödel Machine, and here you run a small version of it.

Work in pairs. This should take you about an hour.

## What you need

- macOS or Linux
- Python 3.10 or newer (check with `python3 --version`)
- An OpenAI API key with credit and access to the models `gpt-6-luna` and `gpt-6.2-sol`. Your key is on the [keys page](https://learn.foundersandcoders.com/machines/keys).

A run costs about $0.15 and stops itself once it has spent $1.

## Setup

```bash
git clone https://github.com/foundersandcoders/recursive-self-improvement.git
cd recursive-self-improvement
python3 -m venv .venv
source .venv/bin/activate
pip install openai matplotlib jupyterlab
```

## Run

In the same terminal:

```bash
export OPENAI_API_KEY=...
jupyter lab recursive-self-improvement.ipynb
```

In JupyterLab, choose Run → Run All Cells. A run takes about 10 minutes.

## Stretch goal

If you finish early, run experiments of your own. The last cell of the notebook lists what you can change.
