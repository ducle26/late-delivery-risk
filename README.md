# Which shipments will arrive late?

A case study for BZAN 6351 (University of Houston, Fall 2026), by Duc (Bill) Le.

Nobody has time to chase every open order. This project tests whether a model can sort shipments by their risk of arriving late, using only facts known before a shipment moves. It compares logistic regression, a decision tree and a random forest on 10,324 USAID shipments of HIV medicines and test kits, 2006 to 2015.

The full write-up, with a game where you try to beat the model, is on my portfolio:
https://ducle26.github.io/bill-portfolio/projects/late-delivery.html

## What I found

- 11.5% of shipments arrived late. Half of those were 12 days late or less.
- Warehouse orders ran late 17% of the time, against 5% for orders shipped straight from the vendor. Warehouse orders by truck were the worst lane, at 23%.
- At the default 50% cut-off, the models are no help: logistic regression flags nothing. Judged as a ranked list, all three beat chance.
- The random forest ranks best (AUC 0.795). Its riskiest 20% of shipments holds 51.8% of all late shipments, against 20% for random picking.
- Destination country and order value matter most, but no single fact explains lateness.

## Files

| File | What it is |
|---|---|
| `BZAN6351_LateDelivery_ML_Report.Rmd` | The R Markdown report I turned in: data checks, cleaning, EDA, three models, evaluation and recommendations, with the full code in an appendix |
| `SCMS_Delivery_History.csv` | USAID Supply Chain Shipment Pricing Data, the original CSV |

## Run it

1. Download this folder and open the `.Rmd` file in RStudio. Keep the CSV beside it.
2. Install the packages once:

   ```r
   install.packages(c("ggplot2", "dplyr", "tidyr", "knitr", "caret", "car",
                      "rpart", "rpart.plot", "randomForest", "pROC"))
   ```

3. Press Knit. It knits to Word by default; choose PDF from the Knit menu if you have LaTeX.

## Data

U.S. Agency for International Development (2017). *Supply Chain Shipment Pricing Data*. Data.gov. https://catalog.data.gov/dataset/supply-chain-shipment-pricing-data

The Data.gov record no longer links a download file, so the original CSV is kept here.
