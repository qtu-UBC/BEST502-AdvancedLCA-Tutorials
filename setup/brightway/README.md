# 🌱 BEST502 Brightway Tutorials

This repository supports learning how to perform Life Cycle Assessment (LCA) using the Brightway2.5 framework in Python.

---

## 🚀 Setup Instructions

### ✅ If you're using **UBC Jupyter Open**
Use the **Brightway setup notebook** to install packages and register the kernel: <br>
▶️ [Click here to launch the setup notebook in Jupyter Open](https://open.jupyter.ubc.ca/jupyter/user-redirect/git-pull?repo=https://github.com/qtu-UBC/BEST502-AdvancedLCA-Tutorials&branch=main&subPath=setup/brightway/brightway_setup_py311_persistent.ipynb)

This will:
- Install Brightway 2.5, `bw2io`, `premise`, `wurst` and related packages using pip
- Register a new Jupyter kernel called **Brightway 2.5**
- Let you run future notebooks with this kernel

**Setup screenshot:** when the last code cell prints `OK - imports work`, take a screenshot of that output and submit it on Canvas by the due date.

---
## 🧪 If you're setting up **locally**
**Step-by-step cheat sheets:** [Mac](BEST502_Brightway_Mac_Local_Setup_Cheat_Sheet_v2.docx) | [Windows](BEST502_Brightway_Windows_Local_Setup_Cheat_Sheet.docx)

### Step 1: Install Anaconda (Required)

Installation of the Brightway environment depends on **Anaconda (or Miniconda)**  
(https://www.anaconda.com/download), which are Python distribution platforms that include Conda package management.

1. Download **Anaconda Individual Edition** from:  
   https://www.anaconda.com/download  

2. Follow the installation instructions for your operating system (Windows, macOS, or Linux).

3. Once Anaconda is installed, open:

   - **Windows:** “Anaconda Prompt”
   - **macOS/Linux:** Terminal

---

### Step 2: Create the Brightway Environment
Install mamba (a faster drop-in replacement for conda)
```bash
conda install -n base -c conda-forge mamba
```

Use the Conda environment file located at:

```bash
environments/brightway25_env.yml
```

Create the environment with:

```bash
mamba env create -f environments/brightway25_env.yml
```

Then register the kernel:

```bash
mamba activate brightway25
python -m ipykernel install --user --name brightway25 --display-name "Brightway 2.5"
```


---

## 📚 Tutorials

Once setup is complete, you can run the following tutorials:

| Tutorial | Description | Kernel |
|----------|-------------|--------|
| [Setup notebook](brightway_setup_py311_persistent.ipynb) | Environment setup for Jupyter Open | base Python |
| [Brightway tutorials](../../tutorials/brightway/brightway_tutorials.md) | Python bridge, importing data and prospective LCA | Brightway 2.5 |

---

## ❓ FAQ

**Q: Why two setup methods?**  
Because UBC Jupyter Open doesn't support full `conda` environment creation, we use `pip` in a notebook for that platform.

**Q: Do I need to run setup every time?**  
No. Once the environment is installed and the kernel is registered, you only need to select `"Brightway 2.5"` in the kernel menu.

---

*Last updated: August 07, 2025*
