# Drosophila Whole-Brain LIF Model Demo

A teaching notebook for **BS40019 Neuro in Bio Experiment** that rebuilds the whole-brain
leaky integrate-and-fire (LIF) model of *Drosophila* from:

> Shiu, P. K. et al. *A Drosophila computational brain model reveals sensorimotor processing.*
> **Nature** 634, 210–219 (2024). https://doi.org/10.1038/s41586-024-07763-9

The model has 138,639 neurons, is wired from the FlyWire connectome (data version v783, the same version the
[FlyWire Codex](https://codex.flywire.ai) shows; the paper used v630), and is simulated with
[Brian2](https://brian2.readthedocs.io). The notebook is an annotated version of `model.py` from the original code at
[philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model).

## Contents

| File | Description |
|---|---|
| `connectome_simulation_demo.ipynb` | The lab notebook |
| `requirements.txt` | Python packages needed to run it |
| `Drosophila_brain_model/` | Connectome data (about 190 MB). **Not in this repo**: the notebook downloads it the first time it runs |

### What the notebook covers

| Part | Topic |
|---|---|
| 1 | LIF + exponential synapse model on a 3-neuron toy circuit |
| 2 | Exploring the connectome data |
| 3 | Building the 138,639-neuron whole-brain model |
| 4 | Exp. A: Which neurons respond to sugar GRN activation |
| 5 | Exp. B: Sugar GRN rate vs. MN9 rate |
| 6 | Exp. C: Silencing a single neuron (choose any neuron by its FlyWire ID) |
| 7 | Exp. D: Sugar + bitter co-activation |
| 8 | Find your own circuit: open-ended questions on the sugar and bitter pathways |

To make the notebook run faster, lower `N_TRIALS` (set near the top of the notebook).

---

## Requirements

- **Anaconda** (or Miniforge): provides `conda` for creating the Python environment
- **C++ compiler** (recommended): Brian2 compiles the model to C++ for speed. Without one it still runs, but more slowly.
- **8 GB of RAM or more** and about 500 MB of free disk space

Python packages (`requirements.txt`): `brian2`, `numpy`, `pandas`, `pyarrow`, `matplotlib`, `notebook`, `ipykernel`

---

## Setup (macOS and Windows)

The steps are the same on both systems. Type every command in:

- **macOS:** **Terminal** (press Cmd+Space and type "Terminal")
- **Windows:** **Anaconda Prompt** (from the Start menu; not the regular Command Prompt)

### 1. Install Anaconda (one time)

Download the installer for your system from <https://www.anaconda.com/download> and run it with the default options. Then open Terminal (Mac) or Anaconda Prompt (Windows) and check that conda works:

```bash
conda --version
```

You should see `(base)` at the start of the prompt.

> **Prefer something lighter?** [Miniforge](https://github.com/conda-forge/miniforge) provides the same `conda` command without the Anaconda Navigator app and pre-installed packages. Every command below works the same.

### 2. Install the C++ compiler (one time, recommended)

- **macOS:** run `xcode-select --install` and click **Install** in the dialog.
- **Windows:** install [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and select the **"Desktop development with C++"** workload.

You can skip this step. The notebook still runs, but the simulations will be slower.

### 3. Create a conda environment (one time)

```bash
conda create -n flybrain python=3.12 git
conda activate flybrain
```

Answer `y` when asked to proceed. Your prompt now starts with `(flybrain)`. Git is installed inside the environment, so you don't need to install it separately.

### 4. Get this repo (one time)

```bash
cd Documents                     # or wherever you want the project folder to live
git clone https://github.com/<USERNAME>/<REPO>.git
cd <REPO>
```

### 5. Install the packages with pip (one time)

With `(flybrain)` active and inside the repo folder:

```bash
pip install -r requirements.txt
```

### 6. Run the notebook

Every time you come back to work on the notebook:

```bash
conda activate flybrain
cd path/to/<REPO>
jupyter lab
```

JupyterLab opens in your browser. Double-click `connectome_simulation_demo.ipynb` in the file panel on the left, then choose **Run → Run All Cells**.

> **Using Anaconda Navigator instead of the terminal:** open Navigator, choose **flybrain** from the
> **Environments** drop-down at the top ("on"), then click **Launch** under JupyterLab and browse to the repo folder.
> You still need the terminal once, for steps 3–5.

---

## Running the notebook

- In the browser tab that opens, choose **Run → Run All Cells**, or press Shift+Enter to run one cell at a time.
- The **first code cell** runs `%pip install -r requirements.txt` in the notebook's own environment, so the notebook works even if you skipped step 5. If it had to install anything new, it stops with a message asking you to **restart the kernel** (**Kernel → Restart Kernel**) and run everything again. You only need to do this once.
- The **second code cell** clones the connectome data into `Drosophila_brain_model/` inside the repo folder. It is skipped if the folder already exists.
- The first simulation cell is slower because Brian2 compiles code the first time.
- To stop Jupyter, press Ctrl+C in the terminal. To leave the environment, run `conda deactivate`.

**VS Code:** install the *Python* and *Jupyter* extensions, open the repo folder, open the notebook,
choose **Select Kernel → `flybrain`**, and click **Run All**.

### Downloading the data by hand (if git fails)

1. Go to [philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model) and click **Code → Download ZIP**.
2. Unzip it, rename `Drosophila_brain_model-main` to **`Drosophila_brain_model`**, and move it into the repo folder:

```
<REPO>/
├── connectome_simulation_demo.ipynb
├── requirements.txt
└── Drosophila_brain_model/
    ├── Completeness_783.csv
    ├── Connectivity_783.parquet
    └── sez_neurons.pickle
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'brian2'` | Jupyter isn't using your environment. Run `conda activate flybrain` **before** starting Jupyter, or select the `flybrain` kernel in VS Code. |
| `conda: command not found` (Mac) or `'conda' is not recognized` (Windows) | On Mac, close and reopen Terminal after installing Anaconda. On Windows, use **Anaconda Prompt**, not the regular Command Prompt. |
| `(base)` instead of `(flybrain)` in the prompt | Run `conda activate flybrain`. Don't install the course packages into `base`. |
| A warning such as `Cannot use Cython, a test compilation failed` | There is no C++ compiler, so Brian2 falls back to slower numpy code. Install Xcode Command Line Tools (Mac) or C++ Build Tools (Windows). |
| `ImportError: Unable to find a usable engine ... pyarrow` | Run `pip install pyarrow` with `(flybrain)` active. |
| `FileNotFoundError: Drosophila_brain_model/...` | The data folder is missing or misnamed. See [Downloading the data by hand](#downloading-the-data-by-hand-if-git-fails). |
| `git: command not found` / `'git' is not recognized` | Make sure `(flybrain)` is active (Git is installed in it). If it still fails, run `conda install git`, or download the data by hand (see above). |
| The kernel dies or the computer freezes | You are out of memory. Close other programs. |

---

## Credits

The model, connectome data, and original code are from Shiu et al. (2024) and
[philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model).
The connectome is from FlyWire (Dorkenwald et al., 2024; Schlegel et al., 2024), and neurotransmitter predictions are from Eckstein et al. (2024).
