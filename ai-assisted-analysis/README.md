# Reviewing an AI-assisted requirements draft

**Synthetic portfolio demonstration** · The prompt and draft below are illustrative. They do not document a client interaction, a recorded model response or a measured productivity gain.

## Business request

“Help menu operators catch pricing mistakes before publishing.”

## Example prompt

> Identify ambiguous terms, propose a validation rule and list the decisions that require stakeholder approval. Use fictional menu data only.

## Draft for review

“Automatically round prices to two decimal places and publish every valid row.”

## Analyst review

**Round excess precision** — The displayed price may differ from the intended price. Should the operator correct the value instead?

**Publish valid rows immediately** — Customers may see an incomplete menu. Should a single error hold the entire batch?

## Revised acceptance criterion

For this exercise, assume the business chooses manual correction and whole-batch validation.

**Given** a menu with prices of 4.50 and 4.999, **when** the operator submits it, **then** hold both rows, identify the second price as exceeding two decimal places and preserve the original value for correction.

The [pricing case study](../case-studies/food-delivery/README.md) carries these decisions into test scenarios and UAT.

[Return to portfolio](../README.md)
