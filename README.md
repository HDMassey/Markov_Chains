# Markov Chains — ECON 512 Modeling (Week 2)

Markov chains model stochastic systems that move between discrete states where the next state depends only on the current state. A transition matrix collects the probabilities of moving from each state to every other state, making it possible to study long-run behavior, simulate paths, and compute quantities like hitting times and stationary (ergodic) distributions.

This project implements a full Markov‑chain workflow on the Weekly Economic Index (WEI) from FRED. The notebook pulls the WEI time series, tests stationarity and AR(1) structure, discretizes the series into histogram bins (states), estimates a transition matrix, and then analyzes Markov‑chain properties such as irreducibility, aperiodicity, and the ergodic distribution. It then simulates future paths, computes mean hitting times to extreme states, estimates probabilities of extreme events, validates the model by comparing simulated moments and AR(1) behavior, and studies persistence, mixing time, and long‑run forecasts.

**What I Learned**
- How to discretize a continuous macro time series into finite Markov states.
- How to estimate and interpret a transition matrix from data.
- How to compute and interpret the ergodic (stationary) distribution.
- How to simulate future paths and map states back to economic values.
- How to compute mean hitting times and extreme‑event probabilities.
- How to compare simulated vs. observed dynamics (moments, PACF, AR(1)).

**Dataset: `pwt100.xlsx`**
`pwt100.xlsx` is a Penn World Table (PWT) v10.0 dataset containing country‑level national accounts and productivity measures. It is included for extension work and related exercises; the main notebook focuses on the WEI series pulled directly from FRED.

**Running the Notebook**
1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies:
   - `pip install pandas numpy matplotlib pandas_datareader statsmodels`
3. Launch Jupyter and open `Markov_Chains_Project.ipynb`.
4. Run all cells in order.

