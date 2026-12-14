# 📦 Postal Delivery System Simulation

## 📌 Project Overview

An Excel-based system simulation project that analyzes postal delivery operations using real-world logistics data, statistical methods, probability distributions, and queueing simulation.

The main objective is to investigate delivery delays, employee workload, waiting times, and potential improvements in operational efficiency.

## 🎯 Project Objectives

- Analyze real-world delivery data.
- Identify suitable probability distributions.
- Perform statistical goodness-of-fit tests.
- Generate pseudo-random numbers using the Linear Congruential Generator (LCG).
- Generate random variables using the Inverse Transform Method.
- Simulate a single-server FIFO delivery system.
- Evaluate system performance and propose improvements.

## 📊 Dataset

- **Dataset:** LaDe – Last-mile Delivery Dataset
- **Location:** Jilin, China
- **Total records:** 31,415
- **Valid interarrival observations:** 29,485
- **Data type:** Real-world logistics data

[Original Dataset](https://huggingface.co/datasets/Cainiao-AI/LaDe/blob/main/delivery/delivery_jl.csv)

[Research Paper](https://arxiv.org/abs/2306.10675)

## ⚙️ Project Methodology

1. Data collection
2. Data cleaning and preprocessing
3. Date and time transformation
4. Data quality assessment
5. Descriptive statistics
6. Histogram analysis
7. Chi-Square goodness-of-fit test
8. Empirical distribution modeling
9. Pseudo-random number generation (LCG)
10. Kolmogorov-Smirnov test
11. Inverse Transform Method
12. FIFO queue simulation
13. System performance analysis

## 📈 Simulation Results

| Performance Indicator | Result |
|---|---:|
| Simulated shipments | 100 |
| Average interarrival time | 7.30 min |
| Average estimated service time | 27.56 min |
| Average waiting time | 912.85 min |
| Maximum waiting time | 2,006 min |
| Average time in system | 940.41 min |
| Employee utilization | 100% |
| Shipments experiencing waiting | 99% |
## 📊 Project Visualizations

### Waiting Time Analysis

The chart illustrates how shipment waiting times accumulate throughout the simulation, highlighting the limitations of a single-server delivery system.

![Waiting Time Analysis](waiting-time-analysis.png)

### Statistical Distribution Analysis

The comparison between observed and expected frequencies demonstrates why the geometric distribution was rejected and an empirical distribution was selected.

![Distribution Fit Analysis](distribution-fit-analysis.png)

## 💡 Key Findings

- Shipment acceptance occurs faster than the modeled service capacity.
- High employee utilization does not necessarily indicate an efficient system.
- A single employee is insufficient under the simulated conditions.
- Increasing staffing capacity and balancing workloads should be evaluated in alternative simulation scenarios.

## ⚠️ Model Limitations

- Acceptance timestamps are used as arrival-time proxies.
- Service times are estimated from consecutive deliveries rather than directly measured.
- Traffic, breaks, geographical routes, and working hours are not explicitly modeled.
- Results represent one simulation run of 100 shipments, not the measured performance of an actual postal center.

## 🛠️ Tools and Skills

- Microsoft Excel
- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Descriptive Statistics
- Data Visualization
- Probability Distributions
- Chi-Square Test
- Kolmogorov-Smirnov Test
- Linear Congruential Generator
- Inverse Transform Method
- Queueing Theory
- System Simulation
- Analytical Thinking

## 📁 Project Structure

Project documentation, statistical analysis, simulation results, and visualizations.

The original dataset is available through the source link above.

## 👩‍💻 Author

**Büşra Cuma**

Computer Engineering | Data Analysis

[LinkedIn](https://www.linkedin.com/in/busra-cuma2/)

[GitHub](https://github.com/BusraCuma22)
