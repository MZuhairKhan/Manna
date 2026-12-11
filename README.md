# Manna

Avalanche activity in the two-dimensional stochastic Manna model


## How to run

All the environments are in 3.12

### uv

```bash
uv sync
uv run --with jupyter jupyter lab manna.ipynb
```

### venv

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install ipykernel matplotlib numpy scipy jupyter
jupyter lab manna.ipynb
```

### conda

```bash
conda create -n manna python=3.12
conda activate manna
pip install ipykernel matplotlib numpy scipy jupyter
jupyter lab manna.ipynb
```

You can also open `manna.ipynb` in VS Code and pick the environment as the kernel.
