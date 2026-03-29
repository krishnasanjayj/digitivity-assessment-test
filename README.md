# Logistics / Delivery Optimization Problem

# Overview

This project solves a **delivery optimization problem** by assigning deliveries to multiple agents efficiently.
The goal is to ensure that deliveries are prioritized and distributed such that each agent has a balanced workload in terms of total travel distance.
##  Input Dataset

The input CSV file contains the following fields:

* **Location ID** – Unique identifier for each delivery location
* **Distance from Warehouse** – Distance between source and destination
* **Delivery Priority** – Categorized as **High / Medium / Low**

---

##  Approach

### 1. Data Preprocessing

* Read the dataset using `pandas`
* Generate or assign **Delivery Priority** based on delivery time
* Compute **distance using Haversine formula** (Store → Drop location)

---

### 2. Sorting Strategy

* Deliveries are sorted using:

  1. **Priority** (High → Medium → Low)
  2. **Distance** (shorter distances first)

---

### 3. Agent Assignment (Core Logic)

* Three delivery agents are used:

  * Agent 1
  * Agent 2
  * Agent 3

* A **Greedy Load Balancing Algorithm** is applied:

  * Each delivery is assigned to the agent with the **lowest current total distance**
  * Ensures **near-equal workload distribution**

---

### 4. Output Generation

* Each delivery is assigned to an agent
* Final output includes:

  * Assigned Agent
  * Total distance handled by each agent
  * Delivery plan

---

##  Algorithm Used

**Greedy Algorithm (Load Balancing)**

At each step:

* Select the agent with the minimum total assigned distance
* Assign the next delivery to that agent

This ensures:

* Efficient distribution
* Reduced imbalance across agents

---

##  Output Example

```
Agent 1:
locations: 37365, 36594, 30708, 2162 ...
total Distance: 431060.0

Agent 2:
locations: 11114, 3343, 14524, 32532 ...
total Distance: 431095.0

Agent 3:
locations: 22379, 23541, 30584, 25287 ...
total Distance: 431082.0
```

---

##  Project Structure

```
├── amazon_delivery.csv
├── amazon_delivery_updatedd.csv
├── final_delivery_plan.csv
├── main.py
└── README.md
```

---

##  How to Run

1. Install dependencies:

```
pip install pandas numpy
```

2. Run the script:

```
python main.py
```
