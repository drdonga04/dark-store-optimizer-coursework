# Chennai Dark Store Network Optimizer

An Operations Research (OR) and geospatial platform for quick-commerce dark store location-allocation, capacity planning, and multi-objective trade-off optimization in Chennai, India.

**Live App:** [Streamlit Community Cloud](https://share.streamlit.io) *(deploying `app.py` from `main`)*

---

## Key Features

- **Capacitated Facility Location (MIP)**: Solves location-allocation to optimality using the SCIP solver via Google OR-Tools with capacity constraints, service radius limits, and customer demand assignment.
- **Sensitivity Analysis & Pareto Frontier**: Explores trade-offs between fixed facility lease overhead and delivery transportation costs across facility limits ($P$).
- **Interactive Geospatial Intelligence**: Leaflet-based map with customer demand heatmaps, store markers, isochrones, coverage gap polygons, and camera lock-on.
- **Executive KPI Dashboard**: Metrics for Net Profit, Total Revenue, Operating Costs, Fixed Lease Costs, Transport Costs, Utilization, and an interactive Store Directory.
- **Dual Themes**: Complete Dark and Light mode styling across UI controls, maps, and Plotly charts.

---

## Visual Overview

### Geospatial Coverage & Store Allocation Map
<!-- Replace with actual screenshot path once captured, e.g. docs/images/map_view.png -->
![Geospatial Coverage Map Placeholder](docs/images/map_screenshot.png)

### Cost vs. Service Trade-Off (Pareto Frontier)
<!-- Replace with actual screenshot path once captured, e.g. docs/images/pareto_frontier.png -->
![Pareto Frontier Placeholder](docs/images/pareto_frontier.png)

---

## Mathematical Formulation (CFLP)

The platform solves a **Capacitated Facility Location Problem (CFLP)** as a Mixed-Integer Linear Program (MILP) using SCIP via Google OR-Tools:

**Sets & Parameters**
- $I$: Set of customer demand zones, each with demand $d_i > 0$.
- $J$: Set of candidate dark store sites, each with daily capacity $Q_j > 0$ and fixed daily lease cost $f_j \ge 0$.
- $c_{ij}$: Per-order delivery cost between customer $i \in I$ and store $j \in J$, computed from distance $d_{ij}$ (vectorized Haversine or OpenRouteService road distance) and transport rate.
- $R_{\max}$: Maximum allowable service radius; edges with $d_{ij} > R_{\max}$ are pruned.
- $P$: Maximum (or exact) number of dark stores permitted to open.

**Decision Variables**
- $y_j \in \{0, 1\}$: $1$ if candidate dark store $j \in J$ is opened, $0$ otherwise.
- $x_{ij} \in [0, 1]$: Fraction of customer $i$'s demand served by store $j$ (binary/integral assignment when full-order assignment is enforced).

**Objective**
$$\min \sum_{j \in J} f_j y_j + \sum_{i \in I} \sum_{j \in J} d_i c_{ij} x_{ij}$$

**Subject to**
1. **Demand Satisfaction**: $\sum_{j \in J : d_{ij} \le R_{\max}} x_{ij} = 1 \quad \forall i \in I$
2. **Store Capacity & Linking**: $\sum_{i \in I} d_i x_{ij} \le Q_j y_j \quad \forall j \in J$
3. **Facility Count Limit**: $\sum_{j \in J} y_j \le P$ (or $= P$ in exact-$P$ sensitivity mode)
4. **Capacity Valid Inequality**: $\sum_{j \in J} y_j \ge \left\lceil \frac{\sum_{i \in I} d_i}{\max_{j \in J} Q_j} \right\rceil$ (and minimum store count cuts to tighten LP relaxation)

---

## Scale & Performance Benchmarks

Benchmarked on the flagship Chennai synthetic datasets (`benchmarks/benchmark_scale.py`, `benchmarks/benchmark_results.txt`) with vectorized NumPy Haversine distance computation, SCIP warm-starts, and capacity cuts:

| Instance Scale (Customers × Stores) | Total Daily Demand | Haversine Matrix Time | Solver Time (SCIP) | Status / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1,000 × 50** | ~15,000 orders/day | 0.0028 s | 30.1 s (limit: 30 s) | `FEASIBLE_LIMIT` (gap 0.28%) |
| **10,000 × 50** | **150,428 orders/day** | **0.036 s** | **35.7 s** | Warm-start + capacity cuts |

- **Automated Verification**: 58+ passing unit tests (`python -m unittest discover -s tests -t . -v`) covering data validation, MILP formulation, sensitivity analysis, routing retries, and coverage geometry.

---

## Project Structure

```text
├── app.py                     # Streamlit web application entrypoint
├── requirements.txt           # Python dependencies
├── src/                       # Core algorithms & mathematical models
│   ├── optimization_model.py  # OR-Tools SCIP MIP model & distance calculations
│   ├── sensitivity_analysis.py# Multi-scenario solver & Pareto frontier engine
│   ├── coverage_geometry.py   # Shapely coverage polygons & gap analysis
│   ├── data_validation.py     # CSV validation schemas & Chennai boundaries
│   └── routing_provider.py    # OpenRouteService road routing & isochrones
├── data/
│   └── examples/              # Pre-loaded customer & store example CSVs
├── sample_test_datasets/      # 8 pre-validated test pairs (15 to 10,000 customers)
├── benchmarks/                # Performance benchmarking scripts & results
├── tests/                     # Automated unit test suite (58+ tests)
├── legacy/                    # Archived Cartesian prototype files
└── .streamlit/                # Streamlit UI & theme configuration
```

---

## Quickstart

### Prerequisites
- Python 3.10, 3.11, or 3.12

### 1. Installation
```bash
# Clone the repository
git clone https://github.com/drdonga04/dark-store-optimizer-coursework.git
cd dark-store-optimizer-coursework

# Set up virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Run the Web Application
```bash
streamlit run app.py
```
Open your browser at `http://localhost:8501`.

### 3. Run Automated Tests
```bash
python -m unittest discover -s tests -t . -v
```

---

## Cloud Deployment

This app is configured for instant deployment on [Streamlit Community Cloud](https://share.streamlit.io):
- **Main file path**: `app.py`
- Continuous deployment is enabled: any push to the `main` branch automatically redeploys the live application.
- *(Optional)* Add `ORS_API_KEY = "your-api-key"` in **App Settings** -> **Secrets** for road routing features, or enter it directly in the sidebar.

---

## License
MIT License.
