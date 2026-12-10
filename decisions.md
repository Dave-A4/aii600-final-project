# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

## 2026-11-04: advertised price of a used Corolla

- Decision. Estimate the advertised resale price, in euros, of a used Toyota Corolla listed in the Netherlands, for cars 1 to 68 months old and built from 1999 through 2004. Use that estimate to set a conservative trade-in offer. The costlier mistake is offering too much.
- Why. The local workbook is 1,000 dealer listings with an advertised price in euros and an age measured as of August 2004. The proposal treats the advertised price as a stand-in for the resale value a bid has to stay under.
- Alternative. A model of the final sale price, or of profit after reconditioning. Those amounts are not in the file.
- Revisit. A file of transaction prices, or of reconditioning costs, would replace the advertised price as the target.

## 2026-12-10: loss ratio that makes the 25th percentile the offer

- Decision. Score an offer ceiling `a` against the advertised price `y`, both in euros, with `L = 3 * max(a - y, 0) + 1 * max(y - a, 0)`. The ceiling is the 0.25 quantile of the predictive distribution.
- Why. The proposal already chose a 25th-percentile valuation and named overpayment as the costlier mistake, without a formula. Under this loss the best action is the 0.25 quantile. The ratio is an assumption that writes that choice down. It is not a cost from a dealer ledger.
- Alternative. Symmetric loss, which would offer the predictive mean and treat one euro too high like one euro too low.
- Revisit. A measured ratio of overpay cost to missed-deal cost other than 3:1.

## 2026-12-10: random 20 percent holdout, seed 600

- Decision. Hold out 20 percent of the rows at random. The seed is 600. The same seed, restarted, is used for the five-fold comparison on the training rows.
- Why. The file is a cross-section of listings as of August 2004. There is no later sale to use as a future period. The test rows are not used to choose columns or to fit.
- Alternative. Hold out the newest cars, treating manufacture year as a forecast horizon. That would answer a question about cars newer than the sample, which is not the cross-section in hand.
- Revisit. A dated sequence of sales after August 2004.

## 2026-12-10: add weight to age, kilometers, and horsepower

- Decision. Fit a linear mean of advertised price on age in months, kilometers, horsepower, and weight in kilograms. The offer ceiling is that mean plus `z_0.25` times the predictive standard deviation.
- Why. On the training rows, five-fold mean loss was 1,915.19 euros per car for age, kilometers, and horsepower (SE 46.20), 1,729.64 with weight added (SE 49.56), and 1,887.64 with diesel and CNG indicators (SE 44.02). The rule, set before looking at the test rows, keeps the proposal model unless another candidate's mean plus its standard error is still below the proposal mean. Weight cleared that bar. The held-out scores below were computed after this choice. Seed 600.
- Alternative. The proposal's three predictors, and the same three plus fuel indicators.
- Revisit. If dropping the cars at 1,400 kg and above removed the weight association. On the training rows it does not: the weight coefficient is 17.70 euros per kg with those rows, and 20.26 without the five of them.

## 2026-12-10: a matched advertised price has loss zero

- Decision. State the value of a perfect prediction as the 1,696.68 euros per car the current ceiling loses on the holdout. Matching the advertised price sets the loss to zero, so that amount is saved, not left behind.
- Why. The note on commit 5b37cd9. The value slide had said a perfect match would still leave 1,696.68 euros per car.
- Alternative. Treating 1,696.68 as loss that remains after the ceiling matches every advertised price.
- Revisit. The holdout scores do not change. The sentence was the mistake. The same note says the normal curve with one spread is the assumption that fails, which the residual section already measures.
