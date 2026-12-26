# Ant Colony Routing Optimization

## Overview
This project simulates the evacuation of an ant colony through a network of rooms and tunnels. The objective is to compute an efficient routing strategy for moving a given number of ants from a starting node (`Sv`) to a destination node (`Sd`), while strictly enforcing the concurrent capacity constraints of each intermediate room.

This repository compares two distinct graph-theory approaches to a constrained network-flow problem: **local dynamic BFS routing** versus **global maximum-flow path pre-calculation**.

---

## Repository Structure

```text
.
├── code/
│   ├── classes_ants.py        # Object-oriented colony models (Salle, Fourmiliere) and .txt parser
│   ├── algo_dynamique.py      # Dynamic greedy routing engine based on BFS distances
│   └── algo_flot_max.py       # Global capacity routing engine (Max Flow / Edmonds-Karp inspired)
├── data/                      # Network topology datasets (.txt)
│   ├── fourmiliere_zero.txt .. fourmiliere_cinq.txt
│   ├── fourmiliere_3D.txt
│   ├── salle_d_at-ant.txt
│   └── La_hormiguera_de_la_muerte.txt
└── ressources/                # Project brief and sample archives
```

---

## Algorithmic Comparison

### 1. Dynamic Greedy Routing (BFS) — `code/algo_dynamique.py`
- **Mechanism:** Computes shortest-path distances to the exit (`Sd`) via Breadth-First Search (BFS), then advances ants step by step toward the nearest available room that strictly reduces their distance to the exit.
- **Strength:** Naturally avoids dead ends and performs well on sparse topologies without costly backtracking.

### 2. Maximum Flow Routing — `code/algo_flot_max.py`
- **Mechanism:** Treats the colony as a capacitated flow network (inspired by Ford-Fulkerson / Edmonds-Karp). Pre-computes augmenting end-to-end paths (BFS/DFS) and allocates flow across parallel routes to prevent congestion.
- **Strength:** Handles "funnel" topologies effectively by preventing ants from saturating large rooms that feed into single-capacity bottlenecks.

---

## Tech Stack
- **Python 3**
- `networkx` (graph modeling and traversal)
- `matplotlib` (network topology visualization)

---

## Setup & Execution

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the dynamic BFS simulation:

```bash
python code/algo_dynamique.py
```

Run the maximum-flow simulation across all datasets in `data/`:

```bash
python code/algo_flot_max.py
```

---

## Input Dataset Format

Each `.txt` file in `data/` defines a colony topology:
- `f=<N>`: total number of ants to evacuate from `Sv` to `Sd`
- `S1 {2}`: room `S1` with a maximum concurrent capacity of `2` (defaults to `1` if omitted)
- `Sv-S1`: bidirectional tunnel connecting two rooms
