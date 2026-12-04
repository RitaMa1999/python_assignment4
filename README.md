# MMGMT 722 – Assignment 4: J&J Market Express

Analysis of J&J Market Express orders: why orders are not ready on time, whether failures can be predicted while an order is still in progress, and what customers say in their reviews.

## Repository structure

```
python_assignment4/
├── code/
│   └── Assignment4.ipynb                          # all code and written answers, Parts 1–4
├── Data/
│   ├── Data with new table and view/
│   │   └── jj_market_express.duckdb               # submitted database: original tables + the tables and views I created
│   └── raw data/
│       └── jj_market_express.duckdb               # original file from A2L, unchanged
└── README.md
```

## Contents of the notebook

| Part | Topic | Main methods |
|---|---|---|
| 1 | Explore and clean the data | SQL in DuckDB: row counts, join checks, duplicate and timestamp checks; views `orders_clean` and `orders_context` |
| 2 | Store dashboard at 7:00pm on Sat, Oct 10 (Elmsford) | SQL + Plotly Express: wait-time distribution, open orders, store load through the day, memo to the shift lead |
| 3 | Predicting failures while orders are in progress | One row per order × 5-minute moment; logistic regression and random forest vs. a baseline (time-based split); remaining time until pickup vs. the rule "promised time − now" |
| 4 | Listening to customers | Fine-tuned DistilBERT for complaint reasons; comparison with an off-the-shelf sentiment model; complaint mix by store |

## How to run

The notebook was written and run in **Google Colab**.

1. Open `code/Assignment4.ipynb` in Colab.
2. For Part 4, switch to a GPU runtime first: *Runtime → Change runtime type → T4 GPU*.
3. Run the first cells. They upgrade DuckDB (`pip install -U duckdb`) and ask you to upload `jj_market_express.duckdb`. Upload the original file in `Data/raw data/` to re-run the notebook from scratch. The file in `Data/Data with new table and view/` already contains every table and view created in the notebook (`orders_clean`, `orders_context`, `moments`, `open_moments`, `store_load`, `features`, `train_moments`, `moments_d`, `open_moments_d`, `store_load_d`, `features_d`, `train_pickup`).
4. After upgrading DuckDB, restart the session (*Runtime → Restart session*) and run the notebook from the top.

Main packages: `duckdb` 2.x, `pandas`, `numpy`, `plotly`, `scikit-learn`, `torch`, `transformers`, `datasets`.

Note: Part 4 fine-tunes DistilBERT on a GPU. Even with a fixed seed, re-training can give slightly different numbers from those quoted in the written answers.

## Note on the commit history

The work was done in Google Colab and pushed to GitHub after the first complete version. Earlier changes can be seen in the notebook's Colab revision history. Later improvements are recorded as separate commits in this repository.

## Use of AI tools

AI tools were used during this assignment. How they were used, where they were wrong, and how the results were checked is described in the AI appendix at the end of the report.
