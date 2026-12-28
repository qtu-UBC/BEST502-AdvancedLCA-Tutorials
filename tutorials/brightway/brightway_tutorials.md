# 📚 Brightway Tutorials

These tutorials are adapted from the official Brightway teaching repository:  
[https://github.com/brightway-lca/from-the-ground-up](https://github.com/brightway-lca/from-the-ground-up)

They cover step-by-step use of Brightway for Life Cycle Assessment (LCA), including supply chain graph analysis, data import, matrix building, and interpretation.

---

## 🚀 Launch Tutorials in Jupyter Open (UBC)

Click a link below to launch the tutorial in your Jupyter Open environment. Make sure you have completed the **Brightway environment setup** first (not needed for tutorial 0).

| Tutorial | Learning outcome | Original link | Run environment |
|----------|------------------|-------------|-------------|
| 0 - Python bridge (start here) | Read the Python patterns used in Brightway code: dictionaries, list comprehensions, tuples and objects. New to Python? Do [A taste of Python](https://ubc-sbr.gitbook.io/industrial-ecology-ed/tutorials/programming) first. | [Link](https://github.com/qtu-UBC/BEST502-AdvancedLCA-Tutorials/blob/main/tutorials/brightway/0%20-%20Python%20bridge_BEST502version.ipynb) | [Launch in Jupyter Open](https://open.jupyter.ubc.ca/jupyter/user-redirect/git-pull?repo=https://github.com/qtu-UBC/BEST502-AdvancedLCA-Tutorials&branch=main&subPath=tutorials/brightway/0%20-%20Python%20bridge_BEST502version.ipynb) |
| 1 - The supply chain graph.ipynb | Understand how to represent supply chains as graphs and explore their structure for life cycle modeling. | [Link](https://github.com/brightway-lca/from-the-ground-up/blob/main/1%20-%20The%20supply%20chain%20graph.ipynb) |[Launch in Jupyter Open](https://open.jupyter.ubc.ca/jupyter/user-redirect/git-pull?repo=https://github.com/brightway-lca/from-the-ground-up&branch=main&subPath=1%20-%20The%20supply%20chain%20graph.ipynb) |
| 2 - Importing data.ipynb | Learn how to import and prepare life cycle inventory (LCI) data into Brightway for further analysis. | [Link](https://github.com/brightway-lca/from-the-ground-up/blob/main/2%20-%20Importing%20data.ipynb) | Local (Anaconda/Jupyter) |
| 3 - Building and using matrices in bw2calc.ipynb | Gain hands-on experience constructing and manipulating matrices for life cycle impact assessment calculations. | [Link](https://github.com/brightway-lca/from-the-ground-up/blob/main/3%20-%20Building%20and%20using%20matrices%20in%20bw2calc.ipynb) | [Launch in Jupyter Open](https://open.jupyter.ubc.ca/jupyter/user-redirect/git-pull?repo=https://github.com/brightway-lca/from-the-ground-up&branch=main&subPath=3%20-%20Building%20and%20using%20matrices%20in%20bw2calc.ipynb) |
| 4 - Interpretation.ipynb | Develop skills in interpreting LCA results, identifying key drivers, and understanding uncertainty. | [Link](https://github.com/brightway-lca/from-the-ground-up/blob/main/4%20-%20Interpretation.ipynb) | [Launch in Jupyter Open](https://open.jupyter.ubc.ca/jupyter/user-redirect/git-pull?repo=https://github.com/brightway-lca/from-the-ground-up&branch=main&subPath=4%20-%20Interpretation.ipynb) |

**Note:** These notebooks are maintained by the Brightway community. For the latest updates and documentation, visit the [Brightway Docs](https://docs.brightway.dev/en/latest/).

---
## 📖 Recommended Reading/Reference Materials

Before or alongside the tutorials, the following resources will help you better understand the concepts:

- [“Learn Brightway” Book](https://learn.brightway.dev/en/latest/content/home.html) – A practical, hands-on guide to understanding and applying Brightway.
- [Official API reference for Brightway](https://docs.brightway.dev/en/latest/content/api) – API reference documentation of Brightway.
- [Cheat sheet for Brightway 2.5](https://docs.brightway.dev/en/latest/content/cheatsheet/index.html) – A basic list of all common Brightway commands.
- [Introduction to Brightway25](https://github.com/brightway-lca/brightway-book/blob/main/content/chapters/BW25/BW25_introduction.ipynb) – A case study demonstrating LCA calculations in Brightway25.
- [Introduction to Brightway inventory data](https://docs.brightway.dev/en/latest/content/overview/inventory.html?utm_source=chatgpt.com) – Introduction to the Brightway graph data schema (for tutorial 1).
- [Documentation for stats_arrays](https://stats-arrays.readthedocs.io/en/latest/) – uncertainty analysis used in Brightway2.
- [Brightway Backwards](https://chris.mutel.org/brightway-from-the-bottom-up.html) – A post that explores Brightway backwards, starting from the mathematical foundations of matrix-based LCA and to the data entry and storage steps (for tutorial 3).
