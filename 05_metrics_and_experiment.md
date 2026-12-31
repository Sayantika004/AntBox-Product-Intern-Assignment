# 05 – Metrics and Experiment

## 1. Product and Experiment Goal

**Product:** InvoiceTrust AI

The goal is to determine whether InvoiceTrust AI helps Finance and Operations users review vendor invoices more efficiently without allowing incorrect AI-extracted information to pass unnoticed.

The metrics and thresholds in this document are **proposed targets for a future pilot**. They are not measured results from the current UiPath prototype.

## 2. North Star Metric

**North Star Metric: Number of invoices completed with human verification per active team per week.**

An invoice counts as completed only when:
- The invoice information has been extracted and checked.
- Any flagged discrepancy has been reviewed by a person.
- The reviewer has recorded a final review decision.

This metric focuses on useful, completed invoice reviews rather than the number of invoices merely uploaded or processed by AI.

## 3. Activation Metric

**Metric: First-review activation rate**

**Definition:** The percentage of new users who complete at least one invoice review, including checking the extracted details and recording a review decision, within 7 days of their first use.

**Formula:**

`Activation Rate = (New users completing a first verified review within 7 days ÷ Total new users) × 100`

**Proposed target:** At least 70% of new users complete their first verified review within 7 days.

**Why it matters:** This shows whether users can reach the first useful result without getting stuck during setup or the first invoice review.

## 4. Retention Metric

**Metric: Week-3 retained-user rate**

**Definition:** The percentage of users who completed their first verified invoice review and then completed at least one more verified invoice review during Week 3 after activation.

**Formula:**

`Week-3 Retention = (Activated users completing a verified review in Week 3 ÷ Total activated users in the cohort) × 100`

**Proposed target:** At least 50% Week-3 retention.

**Why it matters:** The assignment describes a trust problem in which users stop using an AI workflow by Week 3. Measuring repeat verified reviews in Week 3 helps assess whether users continue finding value after their first experience.

## 5. AI Guardrail Metrics

### Guardrail 1: AI Override Rate

**Definition:** The percentage of AI recommendations or extracted values that a human reviewer changes or rejects.

**Formula:**

`AI Override Rate = (AI suggestions changed or rejected by reviewers ÷ Total AI suggestions reviewed) × 100`

**Proposed target:** Below 15% during the pilot.

**Why it matters:** A high override rate may indicate that the AI is frequently producing unreliable suggestions or that its recommendations are not sufficiently clear. Every override should be reviewed to understand the reason. A low override rate alone does not prove that the AI is accurate.

### Guardrail 2: Silent Error Rate

**Definition:** The percentage of audited invoices containing an incorrect AI-extracted critical field that was not identified before the invoice was marked as reviewed.

Critical fields include vendor name, invoice number, currency, subtotal, tax and total amount.

**Formula:**

`Silent Error Rate = (Audited invoices with an undetected critical AI error ÷ Total audited invoices) × 100`

**Proposed target:** Below 1%.

**Why it matters:** An incorrect value that passes through review without being noticed can create financial and operational risk. A sample of completed invoices must therefore be checked against the original invoice document.

## 6. Shadow Mode to Assisted Review Experiment

### Stage 1: Shadow Mode

In Shadow Mode, InvoiceTrust AI analyses invoices and produces extracted details and discrepancy recommendations. These AI outputs are recorded for evaluation but are not used to make or communicate an approval decision. The existing human process remains responsible for the decision.

**Purpose:** Measure extraction quality and identify errors before users rely on AI recommendations.

### Stage 2: Assisted Review

If the Shadow Mode criteria are met, introduce Assisted Review to a limited group of users. The AI displays extracted information, evidence and discrepancy warnings. A human reviewer checks the information and remains responsible for the final decision.

**Purpose:** Test whether AI assistance helps users complete invoice reviews while maintaining human control.

### Ship-or-Kill Rule

**Decision window:** Four consecutive weeks in Shadow Mode.

**Minimum sample:** At least 200 invoices, with a review of critical extracted fields against the original invoice documents.

**Move to Assisted Review only if all of the following are met:**

1. The silent error rate is below 1% across the audited invoices.
2. No unresolved critical vendor, currency or total-amount error is allowed to pass as safe for approval.
3. The AI override rate is below 15%, and the reasons for overrides have been reviewed.
4. The criteria remain satisfied during the four-week evaluation window.

**If the criteria are not met:** Do not move to Assisted Review. Continue Shadow Mode, investigate the errors, improve extraction and discrepancy handling, and run another evaluation before making the decision.

**Important:** Passing these thresholds permits a limited Assisted Review pilot only. It does not permit automatic invoice approval or payment.

## 7. Measurement Plan

| Metric | Measurement method | Evaluation period |
|---|---|---|
| North Star | Count completed invoices with a recorded human review decision | Weekly |
| Activation | Track new users who complete their first verified review | Within 7 days of first use |
| Retention | Track activated users who complete another verified review in Week 3 | Week 3 after activation |
| AI Override Rate | Compare AI suggestions with reviewer changes or rejections | Weekly |
| Silent Error Rate | Audit completed invoices against their original documents | Weekly; assess at least 200 invoices for the stage decision |

## 8. Available Test Dataset and Current Prototype Limitations

### Available Purchase-Order Dataset

The current UiPath Data Fabric `Purchase_Orders` entity contains **7 purchase-order records**. The visible fields include Freight Amount, Total Amount, Tax Amount, PO Date and Subtotal, alongside other fields in the entity.

The workflow uses this entity as the purchase-order reference when comparing an incoming invoice with the corresponding PO. For example, the visible record with a subtotal of 1,260, tax of 100.80 and freight of 35 has a total amount of 1,395.80. This is a sample PO record, not evidence of a 200-invoice evaluation.

**Dataset screenshot:** [View the Purchase_Orders dataset in GitHub](./Part-E/assets/07_purchase_orders_dataset.png)

![UiPath Data Fabric Purchase_Orders dataset showing seven sample records](./Part-E/assets/07_purchase_orders_dataset.png)

### Current Limitations

- The metrics and thresholds in this document are proposed. They have not been measured in a live customer pilot.
- The available Purchase_Orders entity contains 7 records. This is sufficient for a small prototype demonstration, but not enough to validate performance across a broad range of invoices, vendors or edge cases.
- The current UiPath prototype has been debug-tested with sample invoice data. It has not been evaluated on the 200-invoice sample required by the proposed Shadow Mode decision rule.
- Persistent event tracking for activation, retention, overrides and silent errors would need to be implemented before these metrics could be measured reliably.
- The current prototype does not establish a complete persistent audit log or trust score for every correction.
- The prototype does not make real payments or automatically approve invoices.

The next step would be to add the required event logging, run a controlled Shadow Mode evaluation with real authorised test data, and use the results to decide whether a limited Assisted Review pilot is safe.

---

**File name:** `05_metrics_and_experiment.md`  
**Assignment section:** Part E – Define how you would prove it works  
**Marks:** 5
