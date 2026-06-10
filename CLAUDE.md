# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Academic project (AV3, Modelagem em Programação Matemática) solving the **Traveling Salesman Problem (TSP / PCV)** via Integer Linear Programming with the **Miller–Tucker–Zemlin (MTZ)** subtour-elimination formulation. Implemented in Jupyter notebooks using **OR-Tools** (`ortools.linear_solver.pywraplp`, SCIP backend) and **Pandas**. Comments, docs, and output are in Portuguese.

## Running

No build/test/lint tooling — these are notebooks run cell-by-cell (Jupyter / VS Code).

- Install deps: `pip install ortools pandas` (also cell 1 of the notebook). `matplotlib` additionally for the `_matplotlib` notebook.
- Run from the repo root: the notebooks read `docs/dados-gerais-tsp.csv` and `docs/dados-arcos-tsp.csv` via **relative paths**, so the working directory must be the project root or the reads fail.

## Files

- `caixeiro_viajante_mtz.ipynb` — main notebook, MTZ model only.
- `caixeiro_viajante_mtz_matplotlib.ipynb` — same model + matplotlib route visualization.
- `docs/dados-gerais-tsp.csv` — `num_vertices,origem_caminho,destino_caminho` (one row).
- `docs/dados-arcos-tsp.csv` — `origem,destino,custo`, one row per directed arc (complete graph: each `i` has an arc to every `j != i`).

## Model architecture (read before editing the model)

The two notebooks are independent end-to-end builds of the same model; there is no shared module. Editing the model means editing notebook cells. Core structure (in `caixeiro_viajante_mtz.ipynb`):

- Data loaded into: `num_vertices`, `vertices = [1..n]`, `arcos = [(origem, destino, custo), ...]`, and `custo[(i,j)]` dict.
- `origem` (default 1) only **anchors** the MTZ ordering (`u_origem` fixed to `[1,1]`, others `[2,n]`). The TSP cycle visits every city regardless; changing `origem` only changes the print start point, not the route.
- Decision vars: `x[(i,j)] = solver.BoolVar(...)` per arc; `u[v] = IntVar` per city.
- Constraints built by iterating `arcos`, so the model already supports **incomplete graphs** — remove/add CSV rows to drop/add arcs (risk: `INFEASIBLE` if no Hamiltonian cycle exists).
- MTZ constraint `u_i - u_j + n*x_ij <= n-1` is applied only for arcs where `i != origem and j != origem and i != j`. Here `n = num_vertices` is the big-M.
- Solution reconstruction follows `proximo[i] = j` for arcs with `solution_value() > 0.5`, walking from `origem` back to itself.

The model is generic over the CSVs — scaling cities = swapping the CSV files, no code change. MTZ has O(n²) subtour constraints and degrades for large `n`.

README §5 documents likely presentation tweaks (change origin, forbid/force an arc via `solver.Add(x[(i,j)] == 0/1)`, swap solver `'SCIP'`→`'CBC'`, etc.) — consult it before making model variations.
