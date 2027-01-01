# Menu import and pricing validation

**Synthetic portfolio demonstration** · All prices, records and rules are fictional. These are proposed scenarios, with no execution results or platform policies implied.

## Business requirements document

**Objective** — Give menu operators a way to correct invalid prices before a batch reaches a storefront.

- **BR-01** Accept only positive USD amounts entered as digits with an optional decimal point followed by one or two digits. Reject blank prices, signs, currency symbols and excess precision.
- **BR-02** Hold the entire batch if any row fails. Identify each affected row and reason. Allow correction and resubmission before committing the batch once.

**Scope** — One menu and currency per batch. Tax, delivery fees and promotions are outside this example.

## Functional test scenarios

| ID | Input | Expected behavior |
| --- | --- | --- |
| FT-01 | Soup at 0.01 and rice at 5 | Accept both prices |
| FT-02 | 0, blank, -1, $5 and 4.999 | Hold the batch, explain each error and retain the original values without rounding |
| FT-03 | Soup at 4.50 and rice at 0 | Hold both rows and identify rice as invalid |
| FT-04 | Correct rice to 5.00 and resubmit | Import exactly two items once |
| FT-05 | Soup at 4.50 and rice at 4.999 | Hold both rows and flag the extra decimal place on rice. Keep 4.999 for correction |

## UAT scenarios

1. **UAT-01 · Find a pricing issue.** As a menu operator, upload the mixed batch from FT-03. Confirm that the message identifies the rice row and explains why zero is invalid. Verify neither item is published.
2. **UAT-02 · Recover the batch.** Correct the price and resubmit. Verify the menu contains one soup at $4.50 and one rice at $5.00, with no duplicates.

## Requirements traceability matrix

- **BR-01** — FT-01, FT-02, FT-03, FT-04, FT-05 → UAT-01, UAT-02

- **BR-02** — FT-02, FT-03, FT-04, FT-05 → UAT-01, UAT-02

[Return to portfolio](../../README.md)
