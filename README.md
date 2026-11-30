# Beyond the Auction Price

**Essentials of Data Science · Mahindra University · Final Project ·

## Project overview

How much does recent IPL performance improve estimates of winning bids once a player’s published reserve price and auction set are known?

We combined the 2025 IPL mega-auction catalogue, winning bids from two sources, and 2024 IPL performance records. The dataset covers all 182 players sold at the 2025 auction, with winning bids expressed in INR crore. We matched player names across sources, standardized the price units, and verified the sale prices. The final dataset accounts for INR 639.15 crore in winning bids.

## Demonstration video

[Watch the project demonstration](https://drive.google.com/file/d/11Rc57kdMEy9ntJiltg5G4fx1RCi7vhBq/view?usp=sharing)

The video covers data preparation, exploratory analysis, model evaluation, and a live player lookup in the notebook.

## Run in Google Colab

1. Download `IPL_Valuation.ipynb` and `IPL_Final_Project.zip`.
2. Open [Google Colab](https://colab.research.google.com/) and upload the notebook using **File → Upload notebook**.
3. Connect to a CPU runtime. In the **Files** sidebar, upload `IPL_Final_Project.zip`.
4. In the first code cell, set `zip_path` to the ZIP’s actual location. In the Files sidebar, open the menu next to the ZIP and select **Copy path**. Common upload locations are `/content/IPL_Final_Project.zip` and `/IPL_Final_Project.zip`.
5. Select **Runtime → Run all**. The first cell extracts the CSV files into `/content/IPL/data/`. The remaining cells clean and join the data, train and evaluate the models, and write results to `/content/IPL/tables/` and figures to `/content/IPL/figures/`.
6. To look up a player, change `player_name` in the final cell and rerun it. Use the **Historical-only forecast** output to see the estimate from the model trained on 2022 sales.

Upload the ZIP again when starting a fresh Colab runtime. The Python dependencies are listed in [`requirements.txt`](requirements.txt).

## Methodology and results

We compared linear regression, a decision tree, random forest, and gradient boosting against two baselines: the average winning bid in the training data and each player’s published reserve price. We compared models on identical validation splits and selected the random forest by mean absolute error (MAE). We also reported RMSE and R².

| Evaluation | Random forest MAE |
|---|---:|
| Repeated validation on 2025 development data | INR 1.749 crore |
| Final test on 37 held-out players from the 2025 auction | INR 1.048 crore |
| Trained only on 2022 sales and evaluated on all 182 sales from 2025 | INR 1.758 crore |

In the historical evaluation, the reserve-price baseline had an MAE of INR 2.535 crore. This evaluation measures transfer between two auctions. The 37-player test measures performance on held-out players within the same auction.

Removing the published auction set order increased validation MAE by about INR 0.37 crore. Keeping appearances while removing runs and the ten-wicket indicator reduced MAE by about INR 0.04 crore. Runs and the wicket indicator were associated with winning bids, but added little predictive value to the forest once the other inputs were available.

The price analysis covers sold players. Individual prediction gaps measure how far winning bids were from the model estimates.

## Repository contents

| Path | Contents |
|---|---|
| [`IPL_Valuation.ipynb`](IPL_Valuation.ipynb) | Data preparation, exploratory analysis, models, evaluation, and player lookup |
| [`data/`](data/) | Source extracts, player name crosswalks, and cleaned 2022 and 2025 datasets |
| [`tables/`](tables/) | Descriptive statistics, model metrics, feature removal results, and player valuations |
| [`figures/`](figures/) | Price distribution, correlation, model comparison, and other analysis figures |
| [`IPL_Report.pdf`](IPL_Report.pdf) | Final research report |
| [`IPL_Presentation.pptx`](IPL_Presentation.pptx) | Project presentation |
| [`SOURCES.md`](SOURCES.md) | Dataset sources, collection notes, reconciliation decisions, and field definitions |
| [`requirements.txt`](requirements.txt) | Python dependencies |
