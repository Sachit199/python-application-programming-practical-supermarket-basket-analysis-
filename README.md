# Supermarket Basket Analysis (CSU1162 / CSU1162P)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-11557C)

A Python-based market basket analysis project developed for the **End-Term Practical Examination** of **Python Application Programming (CSU1162 / CSU1162P)** at **Shoolini University**.

This project analyzes supermarket transaction bills from Solan to identify frequently co-purchased items, calculate item support and association rule confidence, and generate visualizations to assist with shelf placement and combo offer planning.

---

## Student & Exam Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Sachit Singh Rekwal |
| **Registration ID** | `GF202563859` |
| **Program** | B.Tech CSE (AI) 2025 |
| **University** | Shoolini University |
| **Course** | Python Application Programming (CSU1162 / CSU1162P) |
| **Group & Question** | Group P6 — Question `P6-Q02` (Supermarket Basket Analysis) |

---

## Problem Statement

A supermarket in Solan wants to understand which products are bought together to plan shelf placement and combo offers. Using a dataset of 8 customer bills, the program performs the following steps:

1. Build a `pandas` DataFrame containing `bill_id`, `items` (comma-separated string), and `amount`.
2. Split item strings into lists, strip whitespace, and use `explode()` to create one row per item.
3. Compute each item's **Support**:
   $$\text{Support}(A) = \frac{\text{Bills containing } A}{\text{Total bills}}$$
4. Build a one-hot encoded basket matrix using `pd.crosstab(bill_id, item)`.
5. Compute the item $\times$ item co-occurrence matrix using matrix multiplication (`basket.T @ basket`) and identify the most frequent pair(s), excluding self-pairs along the diagonal.
6. Compute **Confidence** for association rules:
   $$\text{Confidence}(A \rightarrow B) = \frac{\text{co-occurrence}(A, B)}{\text{count}(A)}$$
7. Visualize the co-occurrence matrix as an annotated `seaborn` heatmap and the item support as a labeled `matplotlib`/`seaborn` bar chart.

---

## Dataset

| Bill ID | Items | Amount (INR) |
| :---: | :--- | :---: |
| `1001` | bread, milk, eggs | 210 |
| `1002` | milk, tea, sugar | 320 |
| `1003` | bread, butter, milk | 180 |
| `1004` | tea, sugar, biscuits | 150 |
| `1005` | bread, milk, butter, eggs | 290 |
| `1006` | milk, biscuits | 90 |
| `1007` | tea, sugar, milk | 300 |
| `1008` | bread, eggs | 120 |

---

## Repository Structure

```text
python-application-programming-practical-supermarket-basket-analysis-/
├── GF202563859_P6-Q02.py        # Main Python script for basket analysis and plotting
├── cooccurrence_heatmap.png     # Generated annotated heatmap of item co-occurrence
├── item_support_bar.png         # Generated bar chart of item support
└── README.md                    # Project documentation
```

---

## Getting Started

### Prerequisites

Ensure you have **Python 3.9+** installed along with the following libraries:

- `pandas`
- `matplotlib`
- `seaborn`

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Sachit199/python-application-programming-practical-supermarket-basket-analysis-.git
   cd python-application-programming-practical-supermarket-basket-analysis-
   ```

2. Install the required packages:
   ```bash
   pip install pandas matplotlib seaborn
   ```

### Usage

Run the main script:

```bash
python GF202563859_P6-Q02.py
```

The script prints all intermediate DataFrames, matrices, metrics, and association rules to the console, displays both plots, and saves `cooccurrence_heatmap.png` and `item_support_bar.png` in the working directory.

---

## Key Results

### 1. Item Counts & Support

| Item | Bill Count | Support |
| :--- | :---: | :---: |
| **milk** | 6 | `0.750` |
| **bread** | 4 | `0.500` |
| **eggs** | 3 | `0.375` |
| **sugar** | 3 | `0.375` |
| **tea** | 3 | `0.375` |
| **butter** | 2 | `0.250` |
| **biscuits** | 2 | `0.250` |

### 2. Most Frequent Item Pairs

Excluding diagonal self-pairs, the highest co-occurrence count is **3 bills**, resulting in a three-way tie:
- **`('bread', 'eggs')`** — Bills `1001`, `1005`, `1008`
- **`('bread', 'milk')`** — Bills `1001`, `1003`, `1005`
- **`('sugar', 'tea')`** — Bills `1002`, `1004`, `1007`

### 3. Highlighted Metrics

- **Support(`milk`)**: `0.750` (6 of 8 bills)
- **Confidence(`bread -> milk`)**: `0.750` (3 of 4 bread bills also contain milk)
- **Confidence(`milk -> bread`)**: `0.500` (3 of 6 milk bills also contain bread)

---

## Visualizations

### Item × Item Co-occurrence Matrix Heatmap
![Item x Item Co-occurrence Matrix](cooccurrence_heatmap.png)

### Support of Each Item
![Support of Each Item](item_support_bar.png)

---

## Follow-up Questions & Explanations

### B1. Which pair of items is bought together most often? What is the support of milk and the confidence of bread → milk?
- **Most frequent pair(s):** There is a three-way tie at **3 bills each** between **bread + eggs**, **bread + milk**, and **sugar + tea**.
- **Support of milk:** $\frac{6}{8} = 0.750$ (milk appears in 75% of all bills).
- **Confidence of bread → milk:** $\frac{3}{4} = 0.750$ (75% of bills containing bread also contain milk).

### B2. Why does `basket.T @ basket` give co-occurrence counts, and what do the diagonal values represent?
- **Why it gives co-occurrence counts:** The `basket` matrix has bills as rows and items as columns with binary values (`1` if present, `0` if absent). Its transpose `basket.T` has items as rows and bills as columns. In the matrix product `basket.T @ basket`, each cell $(A, B)$ computes the dot product $\sum_{\text{bill}} \text{basket}[\text{bill}, A] \times \text{basket}[\text{bill}, B]$. A term equals `1` only when both items appear in the same bill, so the sum equals the exact number of bills containing both $A$ and $B$.
- **Meaning of the diagonal:** Each diagonal entry $(A, A)$ computes $\sum_{\text{bill}} \text{basket}[\text{bill}, A]^2$. Since entries are `0` or `1`, this equals the total number of bills containing item $A$ (e.g., `milk = 6`, `bread = 4`). It is excluded when finding distinct item pairs and serves as $\text{count}(A)$ in the denominator of confidence.

---

## Author

**Sachit Singh Rekwal**  
GitHub: [@Sachit199](https://github.com/Sachit199)
