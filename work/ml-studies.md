# Five studies on public data

Each study compares a model with a simple baseline on a real public dataset and says where the model should not be trusted.


| Study | Data | Finding | The catch |
|---|---|---|---|
| Open Source Scout | GitHub public events, 1,182 repository snapshots | 33 top-decile projects in 40 shortlist slots, 27 for the baseline | Only sampled hours are visible, and most of the gain came from one of two dates |
| Inventory Optimizer | UK online retailer, 104 weeks, 50 products | Forecast error down from 42.6% to 33.9% | Costs and stock levels are simulated |
| Campaign Uplift | Hillstrom email experiment, 64,000 customers | No clear advantage for uplift targeting | The honest answer is to keep a random holdout and test again |
| Marketplace Search | Amazon ESCI, 350 test queries | nDCG@10 from 0.701 to 0.728 | A ranking score. Nothing here measures sales |
| Financial Claim Checker | FinQA, 300 test questions | 97 right, 121 wrong, 82 declined | Not usable without a person checking each answer |

All five open in one offline page, `index.html` in `ml-studies`. The studies were developed with AI assistance. Two of the five were retrained in an independent check and gave the same results. The README there lists which.

[← Back to profile](../README.md)
