# ECO372H5F — Problem Set 2

**Your name:** [William Mitchell]
**Student number:** [1007837236]

An open-ended empirical paper. You choose the question, the public data, and the design; this repository
is the reproducible spine that produces your results. See the handout for the full brief and the rubric.

## Workflow
1. **Week 8:** submit your one-paragraph proposal (`proposal/PROPOSAL_TEMPLATE.md`) to the TA. Wait for approval before you build.
2. Put your raw data in `data/raw/` (or write a downloader in `01_build.do`).
3. `01_build.do` cleans it into `data/analysis.dta`; `02_analysis.do` estimates your design, runs your robustness check, and writes the results table and figure to `output/`.
4. Write the paper in `paper/paper_template.tex`; its results table is pulled in with `\input` — no hand-typed numbers.

## How to run it
1. Download or clone this repository ensure python version 3.14 or later is installed, along with pip and the required packages (see below).
2. Install Jupyter by following instructions here https://docs.jupyter.org/en/latest/install/notebook-classic.html 
3. Type:
   ```
   pip install numpy
   pip install pandas
   pip install geopandas
   pip install requests
   pip install diff_diff
   pip install matplotlib.pyplot
   jupyter execute Eco372_PS1.ipynb
   
   ```
   That runs the jupyter notebook with all of the assignement code in it, and writes all tables into `output/` and all figures into the base directory.

   To look at my code open the notebook file in VSCode or any other Python supporting IDE, or type:
   ```
   python -m notebook
   ```
   in the repo directory and then navigate to the notebook to open it in browser instead
## Layout
```
eco372-ps2.ipynb     fetches the data from the Toronto Open Data Portal and runs everything
output/              generated table (results.tex) and figure(s) — committed
paper/               your paper; \inputs output/results.tex
proposal/            your Week-8 proposal
```

## What you submit
The **URL of your GitHub repository** on Quercus. Before the deadline:

- [ ] `do master.do` runs top to bottom on a fresh copy, no errors.
- [ ] `output/` holds your regenerated table and figure.
- [ ] your paper PDF (5–6 pp + tables) is in `paper/`, numbers pulled in via `\input`.
- [ ] your raw data is in the repo, or `01_build.do` downloads it.
- [ ] the repo is accessible to the instructor and TA.
- [ ] the AI-use note below is filled in.

**A random sample of repositories will be run from scratch. Reproducing is part of the mark.**

## Use of AI tools (required note)
You may use AI tools. If you used them substantively, say so: which tool, and for what. You remain
responsible for everything you submit — including the choice of question and design, which is where most
of the marks are, and which is yours to make.

> _Your AI-use note:_
I have not used any AI in the process of doing this assignment.