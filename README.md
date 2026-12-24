# Reinforcement Learning Agent

**Language:** Python  
**Area:** Tabular reinforcement learning

## Overview

This repository explores tabular reinforcement learning through a focused, reproducible Python project. The aim is to understand the underlying algorithms, implement the important components clearly, and evaluate the results rather than treating a machine-learning library as a black box.

## Objectives

- [ ] Define a small discrete environment with states, actions, and rewards.
- [ ] Implement an agent using epsilon-greedy action selection.
- [ ] Implement the Q-learning update rule.
- [ ] Track episode rewards and convergence behaviour.
- [ ] Compare exploration schedules and hyperparameters.

## Planned project structure

```text
reinforcement-learning-agent/
├── data/
│   └── README.md
├── examples/
├── src/
├── tests/
├── .gitignore
└── README.md
```

## Requirements

The planned dependencies are:

- `NumPy`
- `Matplotlib`
- `pytest`

Use a virtual environment and install only the dependencies needed by the implementation. A pinned `requirements.txt` or `pyproject.toml` should be added when the implementation is created.

## Setup

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install the project dependencies once the dependency file is available:

```bash
pip install -r requirements.txt
```

## Data

A small built-in grid-world environment; no external dataset required.

See [`data/README.md`](data/README.md) for data handling guidance. Do not commit secrets, private datasets, or large generated files.

## Running

The implementation and runnable examples will be documented here when the source code is added. The intended entry points will live in `examples/`.

## Testing

Tests will live in `tests/` and should be runnable with:

```bash
python -m pytest
```

## Development principles

- Prefer readable, modular code over premature optimisation.
- Make experiments reproducible with fixed random seeds where applicable.
- Validate input shapes, types, and edge cases.
- Separate training, evaluation, and inference.
- Report meaningful metrics and explain their limitations.
- Document assumptions, design choices, and known limitations.

## Status

**Status:** Project scaffold and documentation prepared; implementation is the next step.

## Licence

Add a licence before publishing code. Also verify the licences of any datasets, pretrained weights, and third-party resources used by this project.
