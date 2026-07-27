`IMPORTANT NOTE`: The joblib file is not saved because of github's file limit. To earn need, you need to run src/notebooks/chicago_map.ipynb

# Chicago Safe Route Recommendation System

## Safe Route Recommendation (General)

This MLOps project recommends the safest walking route between two points in Chicago using historical crime data (2001–2024). The system computes dynamic risk scores at query time using **recency-weighted** (half-life decay) and **spatially-weighted** (Gaussian kernel) crime statistics. Risk at each route point combines:  
`R_i = Crime_Score × Temporal_Modifier × Spatial_Modifier`.  
Route safety aggregates point risks via length-weighted mean and max, combined as `α·R_mean + β·R_max` (α=0.7, β=0.3). The underlying graph is an OSMnx walking network of Chicago.

---

## Version 1 — K-Shortest Paths + Dynamic Risk Scoring

**Approach**: Generates K shortest paths (by distance) via `get_k_shortest_paths`, densifies them, then scores each using the dynamic risk model in `get_safest_route_v1.py`.

**Plus (+)**
- Simple, interpretable pipeline: K-shortest → densify → score → pick minimum combined score.
- Proven risk formula with temporal (hour/month/weekend) and spatial (kernel density) modifiers.
- Combined score balances average risk and worst-case exposure.

**Minus (−)**
- K-shortest paths often yield geometrically similar routes (minor block-level variations).
- Limited route diversity → safety ranking may miss genuinely safer but slightly longer alternatives.
- Temporal modifier is identical across all candidates (by design), so differentiation relies solely on spatial modifier.

---

## Version 2 — Diverse Route Generation + Safety-First Selection

**Approach**: `generate_diverse_routes()` uses **penalized iterative re-routing** — after each shortest path, used edges are penalized (weight × penalty_factor) in a working graph copy, forcing subsequent paths to diverge geometrically. `score_routes_for_safety()` applies the same risk model. Two selectors: `select_safest_then_fastest(top_n=3)` picks fastest among N safest; `select_lexicographic(epsilon=1e-3)` uses safety as primary key with tiny distance tie-breaker.

**Plus (+)**
- Generates genuinely diverse candidate routes (different streets/neighborhoods), not just K-shortest variants.
- Safety-first philosophy: distance/time only breaks ties among already-safe options.
- Two selection strategies offer hard vs. soft safety dominance.

**Minus (−)**
- More complex pipeline; requires tuning `penalty_factor` (default 1.7) and `n_routes`.
- May select significantly longer routes; user-facing apps may need a max-detour constraint.
- Computationally heavier (graph copy + multiple Dijkstra runs).

---

## Project Structure

```
src/
├── notebooks/
│   ├── version1_safe_route_recommendation.ipynb
│   └── version2_safe_route_recommendation.ipynb
├── utils/
│   ├── get_safest_route_v1.py      # Core risk scoring & route selection (V1)
│   ├── get_safest_route_v2.py      # Diverse generation + safety-first selection (V2)
│   ├── get_k_shortest_paths.py     # Yen's algorithm for K-shortest paths
│   ├── get_routes_converter.py     # Densifies routes to ~50-300m segments
│   └── feature_engineering.py      # Crime feature engineering (Crime_Score, etc.)
├── graph/chicago_walk_graph.joblib # OSMnx walking graph
└── data/final_data.csv             # Processed Chicago crime dataset
```