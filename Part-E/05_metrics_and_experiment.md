# 05 – Metrics and Experiment

## 1. Purpose

This document explains how I would evaluate InvoiceTrust AI in a future pilot.

**Important:** I have not conducted this experiment or collected the data described below. The metrics, targets and decision rules are proposed plans for future evaluation. They are not results from my current prototype.

## 2. North Star Metric

**Proposed metric: Number of invoices reviewed by a person with the help of InvoiceTrust AI each week.**

This would show whether the product is helping users complete invoice reviews. The current prototype does not automatically collect this weekly metric.

## 3. Activation Metric

**Proposed metric: First successful invoice review.**

I would measure the percentage of new users who complete their first invoice review with the help of the workflow within 7 days of trying it.

**Proposed target:** 70% of new users.

This would help show whether users can understand and use the workflow to reach a useful result.

## 4. Retention Metric

**Proposed metric: Week-3 returning users.**

I would measure the percentage of users who return and review at least one more invoice during their third week after first using the product.

**Proposed target:** 50% of activated users.

This would help determine whether users continue finding value in the product after their first use.

## 5. AI Guardrail Metrics

These metrics would help check whether the AI is reliable enough to assist with invoice review.

### 5.1 AI Override Rate

I would track how often a human reviewer changes or rejects an AI-extracted value or recommendation.

**Proposed target:** Below 15%.

A high override rate could indicate that the AI is making mistakes or that users do not trust its suggestions. This metric is not currently tracked in my prototype.

### 5.2 Silent Error Rate

I would check how often an incorrect critical invoice detail, such as vendor name or total amount, passes through the review process without being noticed.

**Proposed target:** Below 1%.

This would be measured by checking completed invoice records against their original documents. This metric has not been measured in my current project.

## 6. Proposed Shadow Mode to Assisted Review Decision

**Shadow Mode:** The AI analyses invoices and produces results, but its recommendations are not used to make approval decisions. The existing human process remains responsible.

**Assisted Review:** The AI displays extracted information and discrepancy warnings to help a human reviewer. The human remains responsible for the final decision.

### Proposed ship-or-kill rule

I would consider moving from Shadow Mode to a limited Assisted Review pilot only after:

- At least 200 invoices have been evaluated.
- The silent error rate is below 1%.
- The AI override rate is below 15%.
- These conditions are maintained for four consecutive weeks.

If these conditions are not met, I would not move to Assisted Review. I would continue testing in Shadow Mode, investigate the errors and improve the workflow.

These are proposed criteria only. I have not run a 200-invoice Shadow Mode experiment, and I have not launched an Assisted Review pilot.

## 7. Current Prototype and Dataset

The work completed so far is a UiPath Studio/Maestro prototype. It includes:

- Data Extraction Agent.
- Discrepancy Investigation Agent.
- Purchase-order lookup using UiPath Data Fabric.
- Quick Form for human review.
- Email-generation step.
- Debug testing with sample invoice data.

The UiPath Data Fabric `Purchase_Orders` entity currently contains **7 sample purchase-order records**. This is a small dataset used for prototype testing. It is not a 200-invoice evaluation dataset.

**Purchase Orders dataset screenshot:** [Open the PNG screenshot in the GitHub repository](https://github.com/Sayantika004/AntBox-Product-Intern-Assignment/blob/main/Part-E/assets/07_purchase_orders_dataset.png)

## 8. What Has Not Been Completed

The following work has not been completed as part of this prototype:

- Collecting activation and retention data from users.
- Tracking AI override rate and silent error rate.
- Testing the workflow on 200 invoices.
- Running a formal Shadow Mode experiment.
- Launching an Assisted Review pilot.
- Measuring the proposed targets.
- Implementing a complete analytics and persistent audit-tracking system.

The current prototype has been debug-tested with sample data, but it has not been validated in a live business environment. It does not make real payments.

## 9. Conclusion

The current prototype demonstrates the main invoice-processing workflow and human-review step. The metrics and experiment described in this document are a plan for how I would evaluate the product in a future pilot. Further testing, data collection and tracking would be required before deciding whether InvoiceTrust AI is reliable enough for Assisted Review.


