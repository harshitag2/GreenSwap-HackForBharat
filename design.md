# GreenSwap – Technical Design Document

**Version:** 1.0  
**Last Updated:** 2026-02-15  
**Author:** Kiro Software  

---

## 1. System Architecture
GreenSwap follows a layered architecture pattern, separating presentation logic, simulation engines, and data processing.

![Architecture Diagram](architecture_diagram.md)

### 1.1 Layers
1. **User Interface (Streamlit):** Reactive frontend handling user inputs, map interactions (Folium), and visualization (Plotly/Matplotlib).
2. **Simulation Core (SimPy):** Discrete-event simulation (DES) engine managing state transitions for batteries (Charged -> Depleted -> Charging).
3. **Queueing Models (M/M/c):** Analytical layer using Erlang-C formulas to calculate wait times and loss probabilities.
4. **Optimization Engine:** Hill-climbing and Grid-search algorithms for rebalancing and site selection.
5. **Data Layer:** Manages static CSV configurations, GeoJSON spatial data, and dynamic session state.

---

## 2. Core Components

### 2.1 SimulationEngine (Python Class)
*   **Responsibility:** Orchestrates the entire simulation lifecycle.
*   **Key Methods:**
    *   `run_simulation(days)`: Triggers the SimPy environment.
    *   `calculate_wait_time(c, rho, lambda)`: Implements M/M/c logic.
    *   `distribute_total_demand()`: Allocates city-wide demand using Largest Remainder Method.

### 2.2 Battery & Station Models
*   **Battery Class:** Tracks State-of-Charge (SoC) and charging timers.
*   **Station Class:** Manages pools of `charged`, `depleted`, and `charging` batteries. Handles `charge_step()` every minute.

### 2.3 SpatialUtils
*   **Voronoi Tessellation:** Uses `scipy.spatial.Voronoi` to generate service areas, clipped to the Delhi boundary polygon.
*   **Demand Indexing:** Calculates demand density by overlaying Voronoi polygons with `delhi_pois.geojson` data.

---

## 3. Data Flow

1.  **Initialization:** App loads `stations.csv` and `delhi_pois.geojson`. Voronoi regions are generated.
2.  **Scenario Config:** User adjusts demand sliders or adds stations in "Scenario Builder".
3.  **Redistribution:** `spatial_utils.redistribute_scenario_demand` recalculates demand shares based on new topology.
4.  **Simulation Run:**
    *   `SimulationEngine` initializes SimPy environments for each station.
    *   Simulation runs for 7 days (10,080 minutes).
    *   Hourly snapshots of Queue Length, Wait Time, and Utilization are recorded.
5.  **Visualization:** Results are aggregated and rendered in "Results Analysis".

---

## 4. Key Algorithms

### 4.1 Demand Redistribution (Largest Remainder Method)
Ensures integer-level demand allocation while preserving the exact total city demand.
*   *Input:* Total Demand (Float), Station Weights (List[Float]).
*   *Output:* Integer Demand per Station per Hour.

### 4.2 Rebalancing Optimization (Hill Climbing)
*   *Objective:* Minimize total system wait time.
*   *Method:* Iteratively moves 1 charged battery between stations. If wait time decreases, the move is kept. Repeats until convergence.

### 4.3 Station Recommendation (Grid Search)
*   *Objective:* Minimize standard deviation coverage.
*   *Method:* Overlays a grid (0.02 deg res) over Delhi. Simulates placing a new station at each node. Recalculates demand indices. Returns location with lowest std dev.

---

## 5. UI/UX Design System
*   **Theme:** "GreenSwap" - Dark Blue (#0A2647) primary, Teal (#2E8B57) accents.
*   **Layout:**
    *   **Sidebar:** Navigation & Configuration.
    *   **Main Area:** KPIs, Maps, Charts.
*   **Typography:** Sans-serif (Streamlit default) with custom CSS for headers.
*   **Interactivity:**
    *   Map clicks trigger drill-down visuals.
    *   Sliders update scenario parameters in real-time.

---

## 6. Technology Stack
*   **Language:** Python 3.8+
*   **Frontend:** Streamlit, Folium, Streamlit-Folium
*   **Data Science:** Pandas, NumPy, SciPy (Spatial)
*   **Simulation:** SimPy
*   **Visualization:** Matplotlib, Plotly
