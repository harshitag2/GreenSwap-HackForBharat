# GreenSwap – Product Requirement Document (PRD)

**Project Name:** GreenSwap Digital Twin Dashboard  
**Version:** 1.0  
**Status:** Live / Maintenance  
**Owner:** Kiro Software  

---

## 1. Problem Statement
Operations planners for EV battery swap networks lack a risk-free environment to test "what-if" scenarios. Real-world experimentation with station placement, inventory levels, and pricing strategies is costly and disruptive. Planners need a **Digital Twin** to simulate network performance, identifying bottlenecks and optimization opportunities before capital deployment.

## 2. Solution Overview
A comprehensive, interactive simulation platform that models the physical and operational dynamics of the Delhi battery swap network. It combines discrete-event simulation (DES) with geospatial analytics to provide actionable insights on wait times, utilization, and infrastructure planning.

---

## 3. User Personas
*   **Network Planner:** Responsible for identifying new station locations and capacity upgrades.
*   **Operations Manager:** Monitors real-time network health and rebalances inventory.
*   **Strategy Lead:** Evaluates the financial impact of demand surges (e.g., festivals) or policy changes.

---

## 4. Functional Requirements

### 4.1 Dashboard & Monitoring
*   **Interactive Map:** Display all active swap stations on a Delhi map with real-time status indicators (Healthy/Warning/Critical).
*   **KPI Tracking:** Visualize key metrics: Average Wait Time (min), Lost Swap %, Charger Utilization %, and Idle Inventory.
*   **Service Areas:** Dynamically rendering Voronoi polygons to show catchment areas based on demand density.

### 4.2 Scenario Builder (Simulation)
*   **Demand Modulation:**
    *   Global demand multiplier (0.5x - 2.0x).
    *   Time-windowed surge events (e.g., Festival spikes).
    *   Rain impact toggles (reduced demand during weather events).
*   **Infrastructure Modification:**
    *   Add hypothetical new stations (drag-and-drop or coordinate input).
    *   Modify existing station parameters (Charger count, Inventory cap).
    *   Simulate station outages (Maintenance mode).

### 4.3 Results & Analysis
*   **A/B Comparison:** Side-by-side view of Baseline vs. Scenario KPIs with delta calculations (Improvement/Degradation).
*   **Critical Alerts:** Automated detection of stations exceeding wait-time thresholds (>30 mins).
*   **Charts:** Hourly demand curves and utilization graphs.

### 4.4 Optimization Tools
*   **Rebalancing Tool:**
    *   Algorithm to identify inventory imbalances.
    *   Generate a manifest for moving charged batteries from surplus to deficit stations.
    *   Minimizing system-wide wait time.
*   **Station Recommender:**
    *   Grid-search algorithm to find the optimal location for a *new* station.
    *   Objective: Minimize the standard deviation of demand indices across the network.

---

## 5. Non-Functional Requirements
*   **Performance:** Simulations for a 7-day horizon must complete within 30 seconds.
*   **Usability:** "GreenSwap" theme (Dark Blue/Teal) with clear visual hierarchy and intuitive controls.
*   **Accuracy:** Simulation engine must use statistically valid queueing models (M/M/c) and validated demand profiles.
*   **Scalability:** Architecture should support adding more stations without code refactoring.

## 6. Constraints
*   **Geographic Scope:** Currently limited to Delhi NCR boundaries.
*   **Data Source:** Relies on `hacksmart_frontend.xlsx` and `stations.csv`; missing data falls back to synthetic profiles.
