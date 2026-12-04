# One Stone · Calculus Notebooks

These notebooks are for teaching. Students can run them in Google Colab (no setup, no code to write), and the instructor can run them locally and show them on screen.

## Students: open in Colab

| Notebook | Open |
|---|---|
| `2-1_is_the_river_rising.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/2-1_is_the_river_rising.ipynb) |
| `river-1_readings_are_discrete.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/river-1_readings_are_discrete.ipynb) |
| `river-2_fitting_a_model.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/river-2_fitting_a_model.ipynb) |
| `kinematics-chain-rule/arm-1_forward_kinematics.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-1_forward_kinematics.ipynb) |
| `kinematics-chain-rule/arm-2_joint_speeds.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-2_joint_speeds.ipynb) |

In Colab, choose **Runtime ▸ Run all**. The river notebooks fetch their data from this repository automatically, so nothing needs to be uploaded.
To use your own USGS file, upload it in the Colab **Files** panel (the folder icon), then set `DATA_FILE` in the Settings cell to its name.

## Instructor: one-time setup (Windows)
Open a terminal in this folder and run:

    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt

## Each time
    .venv\Scripts\activate
    jupyter notebook

Open a notebook, then choose **Kernel ▸ Restart & Run All**.

## Format (every topic notebook)
- One relationship shown in five forms: words, symbols, numbers, picture, code.
- Visible cells contain only the math, written to read like the formula (about five lines or fewer).
- Plotting and slider code lives in collapsed cells. In Jupyter they are collapsed with `source_hidden`; in Colab they are titled form cells (`# @title ...`). The prep step below keeps both in sync.
- Collapsed cells are commented for students. Comments say what each block does and how it connects to the math,
  so students who open a cell can see the pattern repeat (define the math -> compute numbers -> draw -> add a slider)
  and build a working ability to read code. Comments explain *why* and *what it shows*, not Python syntax line by line.
- Notation matches the LaTeX handouts: Δt (never h), y for water level, t for time; units on every axis.
- Colors: river blue #1A68A8 (the changing quantity), amber #B8640F (the change), ink #1F2933.

## Notebooks
- `2-1_is_the_river_rising.ipynb`: average rate of change, units, and shrinking Δt
- `river-1_readings_are_discrete.ipynb`: River Project Part 1. Loads gauge data from `data/`, zooms until discreteness is visible, and shows rates computed straight from the data
- `river-2_fitting_a_model.ipynb`: River Project Part 2. Choose a window, fit a line by hand against a cost meter, reveal the least-squares fit, compare it with a quadratic, test predictions beyond the window, and jump to the biggest sudden change. Theme: every symbolic model has a cost
- `kinematics-chain-rule/arm-1_forward_kinematics.ipynb`: Docking Arm 1. A two-link arm on the ISS (L = 8.5 m): joint angles → payload position, the arm's reach, and a small turn → a small move compared with the chain-rule prediction. See [kinematics-chain-rule/README.md](kinematics-chain-rule/README.md)
- `kinematics-chain-rule/arm-2_joint_speeds.ipynb`: Docking Arm 2. The straight docking path at 5 cm/s; joint angles at every moment; joint speeds analytically (the chain rule run backwards) and numerically (Δθ/Δt); the blow-up near a straight arm

## Data
`data/primary-time-series.csv` is the default for both river notebooks. See [data/README.md](data/README.md).

## Editing notebooks
- Clear outputs before committing (`Kernel ▸ Restart & Clear Output`), so diffs stay small and students run fresh.
- If you add a collapsed plotting cell, also give it Colab's collapsed form: set the cell metadata `"colab": {"cellView": "form"}` and start the cell with a `# @title Short description` line.
