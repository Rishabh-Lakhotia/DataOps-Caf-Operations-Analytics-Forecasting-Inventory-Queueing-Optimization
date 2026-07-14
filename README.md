# DataOps Café: Forecasting, Inventory and Workforce Optimization

## Project Overview

DataOps Café is an end-to-end operations analytics project for a growing café business operating three stores and selling 40 beverage products.

Using six months of Point-of-Sale (POS) transactions and a product-level Bill of Materials (BOM), the project develops a repeatable decision-making framework across three connected workstreams:

1. **Demand Forecasting** – Forecast monthly product demand for July to December.
2. **Inventory Management** – Convert product forecasts into ingredient requirements and recommend weekly replenishment levels.
3. **Queueing and Workforce Optimization** – Estimate hourly staffing requirements and construct practical employee shifts.

The purpose is to replace intuition-based planning with a systematic process that supports product availability, reduces inventory risk, maintains acceptable customer waiting times and controls labour requirements.

---

## Business Problem

DataOps Café experienced rapid growth during its first six months of operations. Monthly sales increased from approximately **20,030 units in January to 41,192 units in June**.

This created three operational challenges:

- Future beverage demand must be anticipated accurately.
- Ingredient purchases must balance stockout risk, spoilage and holding cost.
- Staffing must match store-level traffic without creating excessive customer waits or unnecessary labour hours.

---

## Repository Structure

```text
DataOpsCafe/
│
├── DataOpscafe_Product_Level_Demand_Forecasting_Inventory.ipynb
├── DataOpscafe_Optimization.ipynb
│
├── DataOpscafe_POS_StoreABC_with_forecast_corrected.xlsx
├── DataOpscafe_POS_StoreABC.xlsx
├── DataOpscafe_bom_menu.xlsx
│
├── DataOpsCafe_FinalReport.docx
├── DataOpsCafe_FinalDeck.pptx
├── DataOpsCafe_Framework.pptx
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `DataOpscafe_Product_Level_Demand_Forecasting_Inventory.ipynb` | Performs exploratory analysis, model comparison, product-level forecasting, BOM conversion and inventory planning. |
| `DataOpscafe_Optimization.ipynb` | Performs hourly demand analysis, Erlang-C queueing calculations and 4-hour/8-hour shift optimization. |
| `DataOpscafe_POS_StoreABC_with_forecast_corrected.xlsx` | POS data used by the forecasting and inventory notebook. |
| `DataOpscafe_POS_StoreABC.xlsx` | POS data used by the workforce optimization notebook. |
| `DataOpscafe_bom_menu.xlsx` | Product-level Bill of Materials used to translate beverage forecasts into ingredient demand. |
| `DataOpsCafe_FinalReport.docx` | Full business report, assumptions, methods, results and recommendations. |
| `DataOpsCafe_FinalDeck.pptx` | Final presentation of the project and proposed solution. |
| `DataOpsCafe_Framework.pptx` | Data and Decision Analytics framework used to structure the project. |

> **Important:** The notebooks reference the exact filenames shown above. If downloaded files contain suffixes such as `(1)` or `(2)`, rename them before running the notebooks.

---

## Data Sources and Excel Sheets

### POS Data

Both POS workbooks use the sheet:

```text
Transactions Store ALL
```

The POS data contains fields relating to:

- Transaction ID
- Transaction date and time
- Store
- Product
- Quantity
- Unit price
- Product description

The forecasting notebook reads:

```text
DataOpscafe_POS_StoreABC_with_forecast_corrected.xlsx
```

The optimization notebook reads:

```text
DataOpscafe_POS_StoreABC.xlsx
```

### Bill of Materials

The BOM workbook is:

```text
DataOpscafe_bom_menu.xlsx
```

The sheet used is:

```text
cafe_bom_menu_wide
```

It maps each beverage and size to the ingredients and packaging materials required to produce one unit.

---

## End-to-End Workflow

```text
POS Transactions
       │
       ▼
Exploratory Data Analysis
       │
       ├─────────────── Product and monthly demand
       │
       ▼
Demand Forecasting
SMA vs SES vs DES
       │
       ▼
Product Forecasts: July–December
       │
       ▼
BOM Conversion
Product Demand → Ingredient Demand
       │
       ▼
Weekly Inventory Planning
(S, T) Periodic Review Policy
       │
       └─────────────────────────────┐
                                     │
POS Hourly Transaction Patterns      │
       │                             │
       ▼                             │
P95 Hourly Demand                    │
       │                             │
       ▼                             │
M/M/s Queue + Erlang C               │
       │                             │
       ▼                             │
Required Active Baristas             │
       │                             │
       ▼                             │
4-hour and 8-hour Shift Optimization │
       │                             │
       ▼                             │
Final Operations Plan ◄──────────────┘
```

---

# Workstream 1: Demand Forecasting

## Objective

Estimate monthly demand for each beverage product from **July to December**.

## Methodology

The POS data is aggregated across all three stores to create a more stable monthly demand series. Three forecasting methods are compared:

- Simple Moving Average, using a two-period window
- Single Exponential Smoothing
- Double Exponential Smoothing

May and June are used as validation months. The model with the lowest validation Mean Squared Error is selected.

## Selected Model

Double Exponential Smoothing is selected because it records the lowest validation MSE and explicitly captures the upward trend in café demand.

| Model | Parameters | Validation MSE |
|---|---:|---:|
| SMA(2) | `m = 2` | 96,487,275 |
| SES | `alpha = 1.000` | 48,008,851 |
| DES | `alpha = 0.817`, `beta = 0.661` | 25,614,550 |

The selected method is then applied to all 40 products to generate six-month product-level forecasts.

---

# Workstream 2: Inventory Management

## Objective

Translate forecasted product demand into ingredient requirements and recommend weekly replenishment levels.

## Product-to-Ingredient Conversion

For each forecasted product:

```text
Forecasted Product Quantity × BOM Usage per Product
= Forecasted Ingredient Requirement
```

Ingredient demand is then aggregated across all beverages and standardized into suitable units such as kilograms, litres and pieces.

## Inventory Policy

The project uses an **(S, T) periodic review policy**:

- Inventory is reviewed weekly.
- Delivery lead time is assumed to be one week.
- At each review, an order is placed to restore inventory position to the order-up-to level `S`.

The order-up-to level includes:

```text
Expected demand over the protection period
+ Safety stock
```

A cost-driven critical ratio is used to determine the service-level factor for each ingredient. This balances:

- Lost sales caused by stockouts
- Holding cost
- Spoilage risk for perishable ingredients

The inventory model covers **27 ingredients**, including both perishable and non-perishable items.

## Main Result

The cost-optimal policy produces an estimated total inventory cost of approximately:

```text
$3,599 per week
```

It is less costly than applying a uniform 95% or 99% service-level target to every ingredient, particularly because excessive safety stock increases spoilage risk for perishables.

---

# Workstream 3: Queueing and Workforce Optimization

## Objective

Determine how many baristas are required during each operating hour and convert those requirements into practical shifts.

## Hourly Demand

POS transactions are grouped by:

```text
Store → Date → Operating Hour
```

The model calculates average, percentile and maximum hourly demand. The **95th percentile hourly demand** is used for staffing so that schedules remain robust during busy periods.

## Queueing Model

Each store is represented as an **M/M/s queue**:

- Customer arrivals follow a Poisson process.
- Service times follow an exponential distribution.
- `s` represents the number of parallel baristas.
- Customers join a common queue and are served by the next available barista.

Key assumptions include:

| Parameter | Value |
|---|---:|
| Average service time | 1.5 minutes |
| Service rate per barista | 40 customers per hour |
| Maximum expected queue wait | 3 minutes |
| Maximum utilization | 85% |
| Shift lengths | 4 hours and 8 hours |
| Operating window | 06:00–21:00 |

The Erlang-C model increases the number of baristas until both conditions are satisfied:

```text
Expected waiting time ≤ 3 minutes
Utilization ≤ 85%
```

A staffing buffer is then applied to account for breaks, cleaning, ingredient replenishment and operational uncertainty.

> The current optimization notebook default is a **15% buffer**, while the final report and presentation use **25%**. Set the notebook parameter to `0.25` to reproduce the final reported solution.

## Shift Optimization

The buffered hourly requirements are passed into a shift scheduling model.

### Decision Variables

The number of employees assigned to each eligible shift start time and shift length.

### Objective

```text
Minimize total paid labour hours
```

### Constraints

- Every operating hour must have sufficient staff.
- Only 4-hour and 8-hour shifts may be used.
- Every shift must begin and end within store operating hours.
- Staffing variables must be whole numbers.

## Main Result

Using P95 demand and the final project assumptions, the model generates:

| Store | 8-hour Shifts | 4-hour Shifts | Paid Hours per Day |
|---|---:|---:|---:|
| Store A | 3 | 6 | 48 |
| Store B | 3 | 6 | 48 |
| Store C | 4 | 5 | 52 |
| **Total** | **10** | **17** | **148** |

---

# Setup Instructions

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd DataOpsCafe
```

Replace `<your-repository-url>` with the GitHub repository URL.

## 2. Install Python

Python **3.10 or later** is recommended.

Check the installed version:

```bash
python --version
```

## 3. Create a Virtual Environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 4. Install Required Packages

```bash
pip install numpy pandas matplotlib openpyxl jupyter
```

The notebooks primarily use:

- `numpy`
- `pandas`
- `matplotlib`
- `openpyxl`
- Python standard-library modules such as `math`, `re`, `itertools`, `os` and `pathlib`

## 5. Confirm the Filenames

Place the Excel files in the repository root, beside the notebooks, and ensure they have these exact names:

```text
DataOpscafe_POS_StoreABC_with_forecast_corrected.xlsx
DataOpscafe_POS_StoreABC.xlsx
DataOpscafe_bom_menu.xlsx
```

For the files currently supplied with suffixes, rename:

```text
DataOpscafe_bom_menu(1).xlsx
→ DataOpscafe_bom_menu.xlsx

DataOpscafe_POS_StoreABC(2).xlsx
→ DataOpscafe_POS_StoreABC.xlsx
```

The forecasting POS filename already matches the name expected by its notebook.

## 6. Start Jupyter

```bash
jupyter notebook
```

Alternatively:

```bash
jupyter lab
```

VS Code may also be used with the Python and Jupyter extensions installed.

---

# Recommended Execution Order

Run the notebooks in this order:

## 1. Forecasting and Inventory

```text
DataOpscafe_Product_Level_Demand_Forecasting_Inventory.ipynb
```

Run all cells from top to bottom.

This notebook:

1. Loads and validates the POS data.
2. Performs exploratory analysis.
3. compares SMA, SES and DES.
4. Generates product forecasts.
5. Loads the BOM.
6. Converts product demand into ingredient demand.
7. Produces the inventory planning calculations and visualizations.

## 2. Queueing and Workforce Optimization

```text
DataOpscafe_Optimization.ipynb
```

Run all cells from top to bottom.

This notebook:

1. Loads POS transactions.
2. estimates hourly demand by store.
3. Uses P95 demand as the planning input.
4. Calculates queueing performance with Erlang C.
5. Determines active staffing requirements.
6. Applies the operating buffer.
7. Optimizes 4-hour and 8-hour shifts.
8. Produces store schedules and coverage charts.

---

# Reproducing the Final Report

To align the notebook results with the final report:

- Use P95 hourly demand for workforce planning.
- Set average service time to 1.5 minutes.
- Set maximum queue waiting time to 3 minutes.
- Set maximum utilization to 85%.
- Change the staffing buffer in the optimization notebook from `0.15` to `0.25`.
- Use only 4-hour and 8-hour shifts.
- Keep the operating window at 06:00–21:00.

---

# Outputs

The notebooks generate results directly in the notebook, including:

- EDA tables and charts
- Monthly demand comparisons
- Forecast validation results
- Product-level forecasts for July–December
- Ingredient-level demand requirements
- Inventory service levels and order-up-to values
- Hourly staffing requirements
- Queue performance metrics
- Optimized store shift schedules
- Staffing coverage visualizations

Generated charts and tables do not need to be manually downloaded before running the project. They are recreated when the notebook cells are executed.

---

# Assumptions and Limitations

- Only six months of sales history are available.
- Seasonal forecasting is not applied because the available history is too short for reliable seasonal estimation.
- Demand forecasting is performed using combined demand across all three stores.
- One central warehouse is assumed to serve all stores.
- Inventory is reviewed weekly.
- Inventory delivery lead time is assumed to be one week.
- The queueing model assumes Poisson arrivals and exponentially distributed service times.
- A common queue and identical barista service rates are assumed.
- Labour cost differences, employee availability and individual break assignments are not explicitly modelled.
- Forecasts and operating plans should be refreshed whenever new POS data becomes available.

---

# Business Value

The project creates a connected planning process:

```text
Forecast future demand
→ Prepare the correct ingredients
→ Schedule the correct number of employees
```

This helps DataOps Café:

- Reduce reliance on intuition
- Improve product availability
- Limit excess inventory and spoilage
- Prepare for morning peak demand
- Maintain customer service targets
- Avoid unnecessary paid labour hours
- Refresh decisions as new POS data becomes available

---

## Supporting Documents

For additional detail, refer to:

- `DataOpsCafe_FinalReport.docx`
- `DataOpsCafe_FinalDeck.pptx`
- `DataOpsCafe_Framework.pptx`

These files explain the business context, assumptions, equations, findings and final recommendations in greater depth.
