# 2026 European Supply Chain Network Optimization (CFLP)

An Operations Research and Supply Chain Analytics project using **Mixed-Integer Linear Programming (MILP)** in Python (`PuLP`, `pandas`, `NumPy`, `matplotlib`) to optimize manufacturing plant locations, capacity sizing, and monthly distribution flows across **Germany, France, Spain, Czechia, and Poland**.

---

## 1. Business Problem & Executive Summary

### Strategic Trade-Off
European manufacturers face a classic network design trade-off between **nearshoring to Central/Eastern Europe** (leveraging lower hourly labor rates and prime industrial rents in Czechia and Poland) versus **producing closer to Western demand hubs** (Germany and France) to minimize road freight, highway tolls, and manufacturing grid carbon intensity.

This MILP model optimizes two simultaneous decisions across a **4.5M units/month (`4,500,000` units/month)** European market:
1. **Facility Footprint:** Which `Low` (`500k` units/mo) or `High` (`1,500k–2,000k` units/mo) capacity plants to open in each country.
2. **Allocation Flows:** How many units to ship across each of the 25 origin–destination lanes to satisfy **100% of national market demand** at minimum total monthly cost.

---

## 2. 2026 Empirical Dataset & Benchmarks

All cost, capacity, freight, demand, and emissions inputs are structured in `Data/EU_Supply_Chain_2026_Dataset_2.xlsx` (7 worksheets) and anchored to 2026 European benchmarks (see [`Data/sources.md`](./Data/sources.md)):

* **Labor & Energy (`Overview_2026`):** Eurostat Labour Cost Index (Q2 2026) & Non-Household Electricity Prices (`nrg_pc_205`, 2026 S1).
* **Road Freight (`freight_costs`):** IRU / Upply / Ti European Road Freight Benchmark 2026 (`1 FTL Truck = 1,000 units`), including German CO₂ *LKW-Maut* and Poland *e-TOLL*.
* **Real Estate & CAPEX (`fixed_cost` & `capacity`):** CBRE / BNP Paribas Real Estate European Logistics Prime Rents (Q1–Q3 2026).
* **Carbon Intensity (`sustainability_co2`):** European Environment Agency (EEA) 2026 National Grid Carbon Intensity (`gCO₂e/kWh`).

### Country-Level Parameter Breakdown (2026)

| Country (Hub City) | Monthly Demand (Units) | Unit Variable Cost (€/Unit) | Fixed Cost: Low / High (k€/Mo) | Capacity: Low / High (kUnits/Mo) | Grid Carbon Intensity (`gCO₂e/kWh`) | Unit Prod. Emissions (`kg CO₂/Unit`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Germany** (Munich) | 1,850,000 | €13.47 | €3,450k / €7,650k | 500k / 1,500k | 310 | 1.395 |
| **France** (Lyon) | 1,150,000 | €13.05 | €3,120k / €6,920k | 500k / 1,500k | 48 | 0.216 |
| **Spain** (Madrid) | 620,000 | €9.76 | €2,380k / €5,280k | 500k / 1,500k | 135 | 0.608 |
| **Czechia** (Prague) | 280,000 | €8.72 | €2,150k / €4,790k | 500k / 1,500k | 385 | 1.732 |
| **Poland** (Warsaw) | 600,000 | €8.73 | €1,890k / €4,180k | 500k / 2,000k | 560 | 2.520 |
| **Total / Network** | **4,500,000** | — | — | — | — | — |

### 2026 Road Freight Matrix (`€/FTL Truck = 1,000 Units`)

| Origin \ Destination | Germany | France | Spain | Czechia | Poland |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Germany** | €520 | €1,460 | €2,540 | €770 | €1,780 |
| **France** | €1,460 | €520 | €1,850 | €1,670 | €2,380 |
| **Spain** | €2,540 | €1,850 | €440 | €2,870 | €3,750 |
| **Czechia** | €770 | €1,670 | €2,870 | €350 | €1,230 |
| **Poland** | €1,780 | €2,380 | €3,750 | €1,230 | €440 |

---

## 3. Multi-Scenario Results & Strategic Takeaways

To stress-test network resilience and quantify sustainability trade-offs, four strategic 2026 scenarios were evaluated:

| Scenario | Total Monthly Cost (€) | Fixed Cost (€/Mo) | Variable Cost (€/Mo) | vs. Baseline | CO₂ Emissions (Tons/Mo) | Optimal Plant Footprint |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Baseline (2026)** | **€58,587,900** | €13,500,000 | €45,087,900 | `0.0%` | **8,808 t** | Spain (Low), Czechia (Low + High), Poland (High) |
| **2. Poland Mega-Hub (2x Cap)** | **€57,848,400** | €10,740,000 | €47,108,400 | **`-1.3%`** | **10,384 t** | Spain (Low), Poland (High — 4M Cap) |
| **3. Freight Surge (3x FTL)** | **€69,203,700** | €13,500,000 | €55,703,700 | **`+18.1%`** | **8,808 t** | Spain (Low), Czechia (Low + High), Poland (High) |
| **4. Green CO₂ Cap (<=5,500t)** | **€65,842,900** | €17,460,000 | €48,382,900 | **`+12.4%`** | **5,182 t** | France (Low), Spain (Low + High), Czechia (High) |

![Scenario Comparison](./Data/Scenario%20Comparison.png)

### Baseline Optimal Allocation Flows (`4,500,000 Units/Month`)
* **Czechia (`Low` + `High` = 2,000,000 capacity):** Ships `1,850,000` units to Germany (`100%` of German demand at `€9.49/unit` landed cost vs. `€13.99/unit` locally) and `150,000` units domestically to Czechia.
* **Poland (`High` = 2,000,000 capacity):** Ships `1,150,000` units to France (`100%` of French demand at `€11.11/unit` vs. `€13.57/unit` locally), `600,000` units domestically to Poland, `130,000` units to Czechia, and `120,000` units to Spain.
* **Spain (`Low` = 500,000 capacity):** Produces `500,000` units locally to cover `80.6%` of Spanish demand (`€10.20/unit` local vs. `€12.48/unit` shipped from Poland).
* **Germany & France (`0` plants):** Operate purely as distribution/consumption markets in the cost-optimal baseline.

### Key Strategic Takeaways
1. **Nearshoring Dominance & Hybrid Regional Balance:** Under 2026 cost structures, serving Germany from Czechia (`€9.49/unit` landed cost vs. `€13.99/unit` locally) and France from Poland (`€11.11/unit` vs. `€13.57/unit`) saves millions in fixed and variable costs, while a regional `Low` plant in Spain avoids the `€3,750/FTL` long-haul penalty from Poland.
2. **Cost vs. Carbon Trade-Off:** Expanding Poland's capacity (`2,000k -> 4,000k` units/mo) cuts total cost by **€739.5k/month (`-1.3%`)** by eliminating Czechia's fixed overhead, but raises emissions by **+17.9% (`+1,576 t/mo`)** due to grid carbon intensity (`560 gCO₂e/kWh`). Enforcing a **5,500-ton CO₂ cap** shifts production into nuclear/renewable-heavy France (`48 gCO₂e/kWh`) and Spain (`135 gCO₂e/kWh`), cutting emissions by **41.2% (`-3,626 t/mo`)** at a **+12.4% (`+€7.26M/mo`)** cost premium—an implied **carbon abatement cost of ~€2,001 per metric ton avoided**.
3. **Resilience to Logistics Volatility:** Tripling road freight (`3x FTL`) increases monthly spend by **+18.1% (`+€10.62M/mo`)** without changing optimal plant locations, confirming that Western European wage and fixed overhead differentials outweigh transport shocks.

---

## 4. Technical Walkthrough of the Code

### Pipeline Architecture

```text
EU_Supply_Chain_2026_Dataset_2.xlsx (7 Tabs)
        │
        ▼  [Stage 1: pandas Ingestion & Feature Engineering]
5x5 Landed Cost Matrix (€/Unit) + Capacity, Fixed Cost, Demand & CO2 Tables
        │
        ▼  [Stage 2 & 3: PuLP MILP Formulation]
25 Continuous Flow Variables (x_ij) + 10 Binary Plant Variables (y_is)
        │
        ▼  [Stage 4: Modular Scenario Engine]
run_supply_chain_model() -> Baseline | 2x Poland Hub | 3x Freight | Green CO2 Cap
        │
        ▼  [Stage 5: Executive Output & Visualization]
Comparison DataFrame + 300 DPI Dual-Panel Charts (Scenario Comparison.png)
```

### Stage 1: Data Ingestion & Feature Engineering (`pandas`)
* **Structured Input Loading:** Using `pd.read_excel(..., skiprows=3, index_col=0)`, the notebook parses all operational worksheets into indexed `DataFrames` keyed by the 5 countries (`['Germany', 'France', 'Spain', 'Czechia', 'Poland']`).
* **Landed Cost Matrix:** Rather than computing manufacturing and transport separately inside the solver loop, vectorized `pandas` arithmetic pre-computes a `5 x 5` `landed_cost` matrix (€/unit) using the `1 FTL = 1,000 units` conversion:

```python
UNITS_PER_TRUCK = 1000
landed_cost = var_prod_costs + (freight_costs / UNITS_PER_TRUCK)
```

### Stage 2: MILP Decision Variables (`PuLP`)
The network is formulated as a **Mixed-Integer Linear Program (`pulp.LpMinimize`)** with two decision variable dictionaries defined via explicit keyword arguments (`lowBound`, `upBound`, `cat`) for full `PuLP 3.x` compatibility:
1. **Continuous Allocation Variables (`ship_units[(i, j)]`):** `25` non-negative continuous variables (`x_{i,j} >= 0`) representing monthly shipment quantities from plant country `i` to market `j`.
2. **Binary Location Variables (`open_plant[(i, s)]`):** `10` binary switches (`y_{i,s} in {0, 1}`) determining whether a `Low` or `High` capacity facility is opened in country `i`.

### Stage 3: Mathematical Formulation (Objective & Constraints)

**Objective Function — Minimize Total Monthly Cost:**

    Minimize Z = ∑ᵢ ∑ₛ (Fᵢ,ₛ × 1,000 × yᵢ,ₛ) + ∑ᵢ ∑ⱼ (Cᵢ,ⱼ × xᵢ,ⱼ)

* `Fᵢ,ₛ`: Monthly fixed plant overhead in country `i` for capacity size `s` (`k€`)
* `Cᵢ,ⱼ`: Unit landed cost (`€/unit`) from plant `i` to market `j`
* `yᵢ,ₛ ∈ {0, 1}`: Binary plant opening decision (`1` = Open, `0` = Closed)
* `xᵢ,ⱼ ≥ 0`: Continuous monthly shipment quantity (`units`) from `i` to `j`

**Constraint 1 — 100% Demand Satisfaction (Equality):**

    ∑ᵢ xᵢ,ⱼ = Dⱼ    for all markets j ∈ J

**Constraint 2 — Big-M Plant Capacity Linking Constraint (Inequality):**

    ∑ⱼ xᵢ,ⱼ ≤ ∑ₛ (Kᵢ,ₛ × 1,000 × yᵢ,ₛ)    for all plant countries i ∈ I

**Constraint 3 — Optional ESG Carbon Cap (Inequality):**

    ∑ᵢ ∑ⱼ ((Eᵢ / 1,000) × xᵢ,ⱼ) ≤ E_max

* `Dⱼ`: Monthly market demand (`units`) in country `j`
* `Kᵢ,ₛ`: Monthly plant capacity (`kUnits`) in country `i` for size `s`
* `Eᵢ`: Unit manufacturing emissions (`kg CO₂/unit`) in country `i`
* `E_max`: Maximum monthly manufacturing carbon cap (`metric tons CO₂`)

### Stage 4: Modular Scenario Engine (`run_supply_chain_model`)
* **Encapsulation:** The CBC branch-and-bound solver (`pulp.PULP_CBC_CMD(msg=0)`) is encapsulated inside `run_supply_chain_model(scenario_name, var_df, freight_df, fixed_df, cap_df, demand_df, max_co2_tons=None)`.
* **Data Immutability:** Scenario perturbations operate exclusively on `.copy()` DataFrames before solver invocation, preventing baseline state mutation across runs.
* **Automated Aggregation:** Each run extracts `.varValue` outputs, computes resulting CO₂ emissions, and returns a structured dictionary compiled into `summary_df` with automated percentage variance (`Cost_vs_Baseline_%`).

### Stage 5: Automated Visualization (`matplotlib`)
The final visualization block exports high-resolution (`300 DPI`) dual-panel figures comparing **Stacked Monthly Network Costs (Fixed Overhead vs. Variable Production & Freight in €M)** and **Monthly Manufacturing CO₂ Emissions (Metric Tons)** against the `5,500 t` EU Green Cap threshold.

---

## 5. Repository Structure & Reproduction

```text
Capacitated-Facility-Location-Problem/
├── Data/
│   ├── EU_Supply_Chain_2026_Dataset_2.xlsx
│   ├── Scenario Comparison_1.png
│   ├── Scenario Comparison.png
│   └── sources.md
├── notebooks/
│   └── EU_Supply_Chain_Optimization_2026.ipynb
└── README.md
```

### How to Run
1. Install required packages: `pip install pulp pandas openpyxl matplotlib`
2. Place `EU_Supply_Chain_2026_Dataset_2.xlsx` in the working directory (or upload via `google.colab.files.upload()`).
3. Run all cells sequentially in `notebooks/EU_Supply_Chain_Optimization_2026.ipynb` to reproduce the exact optimal baseline (`€58,587,900/month`), multi-scenario table, and exported charts.
