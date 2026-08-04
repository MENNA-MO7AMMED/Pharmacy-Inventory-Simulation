# Pharmacy Inventory Simulation & Optimization System

![Version](https://img.shields.io/badge/version-2.0-blue.svg)
![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20React%20%7C%20SciPy-success.svg)

An enterprise-grade, data-driven simulation system designed to solve complex pharmaceutical inventory challenges. It balances the high costs of drug stockouts against the financial risks of overstocking and expiry, utilizing robust Operations Research models (Newsvendor) and Monte Carlo simulations.

---

## 🏗 System Architecture

The system follows a strict decoupled (client-server) architecture:

| Layer | Technology | Responsibility |
|---|---|---|
| **Backend** | Python 3.11 + FastAPI + NumPy/SciPy | Monte Carlo engine, math models, REST API |
| **Frontend** | React 18 + Vite + Recharts + Framer Motion | UI, parameter control, interactive visualizations |
| **Transport** | HTTPS/JSON (Axios) | Stateless request/response |

### Directory Structure

```text
Simulation_Project/
├── backend/
│   ├── config.py          ← Single Source of Truth for all base constants
│   ├── demand.py          ← Normal demand generation with seasonality
│   ├── inventory.py       ← AgeBucket FIFO engine, PipelineQueue, daily logic
│   ├── simulation.py      ← Orchestrator: multi-period loop, KPI summaries, stress tests
│   ├── main.py            ← FastAPI router & Insights heuristics engine
│   └── requirements.txt   ← Python dependencies
│
├── frontend/
│   ├── src/
│   │   ├── api.js         ← Axios HTTP client to backend
│   │   ├── App.jsx        ← React Root component
│   │   ├── components/
│   │   │   └── Dashboard.jsx ← Main Controller: handles state, charts, sidebar
│   │   └── index.css      ← Global styling & glassmorphism theme
│   └── package.json       ← NPM dependencies
│
├── archive/               ← Legacy backup and patch scripts
├── main.py                ← Local Python CLI runner (legacy)
└── pharmacy_inventory_simulation_v2.ipynb ← Original exploratory notebook
```

---

## 🧮 Core Mathematical Models

The system relies on solid operations research principles to balance costs.

### Daily Profit Equation
At the end of each simulated day, profit is calculated as:
```text
Profit = (p × Units Sold) 
       - (c × Units Ordered) 
       - (pi × Unmet Demand) 
       - (dc × Expired Units) 
       - (h × Remaining Inventory)
```
*Where `p` = selling price, `c` = cost price, `pi` = shortage penalty, `dc` = disposal cost, `h` = holding cost.*

### The (R, Q) Reorder Policy
Inventory Position (IP) is defined as:
`IP = On-Hand Inventory + Pipeline Queue (orders in transit)`

The decision rule at the end of each day is:
**`If IP <= R, then order quantity Q`**

### Reorder Point (R) & Safety Stock (SS)
The system calculates required Safety Stock (SS) based on the target cycle service level ($\alpha$), lead time ($L$), and demand variance ($\sigma^2$):
```text
R = (μ × L) + (z_α × σ × √L)
```
Where `z_α` is the inverse Normal CDF score for the target service level.

### FIFO Expiry Logic & Substitution
- **FIFO:** Every received order is tracked in an "Age Bucket". The system strictly sells oldest stock first. If a bucket's age exceeds shelf-life `K`, it is discarded as waste.
- **Substitution:** If Product A is out of stock, a percentage of demand (e.g., 80%) can be satisfied by a substitute Product B, reducing the lost sales penalty.

---

## 🖥 Executive Dashboard User Manual

The frontend React app is the primary interface for managing simulations without touching code.

### 1. Sidebar Parameters
- **Demand:** `μ` (mean) and `σ` (standard deviation). Higher variance requires more safety stock.
- **Policy:** `Q` (order size) and `R` (reorder point). Use the **Auto-Suggest R** tool to automatically calculate `R` for a desired target Service Level (e.g., 0.95).
- **Constraints:** Lead Time `L` and Shelf Life `K`.
- **Economics:** Modify Selling Price and Unit Cost to see immediate ROI changes.

### 2. Interactive Charts
- **Inventory Timeline (Live Trace):** An Area Chart visualizing the classic (R, Q) "sawtooth" pattern. You can play a Live Trace to watch the simulation step day-by-day.
- **Profit vs. Q Curve:** Shows the "Sweet Spot". It plots theoretical profit across different Order Quantities to find the peak (optimal Q).
- **Sensitivity Heatmap:** A 2D grid exploring combinations of `R` and `Q`. Find the brightest "coral" cell for the optimal mix.

### 3.Executive Insights Engine
Instead of just raw data, the backend AI heuristic engine analyzes simulation results to generate plain-English advice:
- **Safety Stock Alerts:** Warns if service levels drop below 90% and suggests raising `R`.
- **Waste vs. Shortage Tradeoffs:** Identifies if you are losing more money to expiry waste (suggests lower `Q`) or stockouts (suggests higher `Q`).
- **Epidemic Vulnerability:** Runs an automatic 2.5x demand surge stress-test to warn of severe brittleness.

---

## 🚀 How to Run Locally

### 1. Start the FastAPI Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
*The API will be available at `http://localhost:8000`.*

### 2. Start the React Frontend
Open a new terminal window:
```bash
cd frontend
npm install
npm run dev
```
*The Dashboard will be accessible at `http://localhost:5173`.*

---
*Created by Mostafa Ayman, Mayer Romany, Basmala Abo Elhamed, Menna Mohamed. For internal enterprise use.*
