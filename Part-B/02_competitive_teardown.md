# Part B: Competitive Teardown

## 1. Objective

The objective of this competitive teardown was to evaluate how existing expense and invoice management tools handle document uploads, AI-based data extraction, error detection, human review, and activity tracking.

I tested two real tools:

1. **Dext**
2. **Zoho Expense**

Both tools were tested using the same fictional vendor invoice to make the comparison consistent.

The invoice was created only for product testing and does not represent a real business transaction.

## 2. Testing Methodology

I performed two realistic tasks using both tools.

| Task | What I tested |
|---|---|
| Task 1: Invoice processing | Uploading a vendor invoice and checking whether the tool could capture important invoice details. |
| Task 2: Review and correction | Checking extracted information, identifying inconsistencies, exploring editing options, and reviewing the activity history. |

### Sample Invoice Details

- Vendor: ABC Office Supplies
- Invoice Number: INV-2026-104
- Invoice Date: 15 December 2026
- Due Date: 30 December 2026
- Subtotal: ₹10,000
- CGST: ₹900
- SGST: ₹900
- Total: ₹11,800

## 3. Tool 1: Dext

### Task 1: Uploading and Extracting Invoice Details

I uploaded the sample invoice to Dext under the Costs section.

Dext automatically processed the document and displayed extracted information.

**Observed results:**

- Supplier name was identified as ABC Office Supplies.
- Invoice date was identified correctly.
- Invoice reference number was identified correctly.
- Due date was identified correctly.
- Total amount was displayed as ₹11,800.
- However, the net amount was displayed as ₹11,800 instead of the invoice subtotal of ₹10,000.
- The tax amount was initially displayed as ₹0, although the invoice contained ₹1,800 in total tax.

This showed that the tool could capture several important fields, but the financial breakdown still required human verification.

**Friction and trust issue:**

The extracted information looked complete at first, but the net amount and tax amount did not match the original invoice. A user who trusts the displayed values without checking the source document could accept incorrect financial information.

### Dext Upload Evidence

![Dext invoice upload](assets/dext/01_dext_upload_receipt.png)

### Dext Extraction Evidence

![Dext extracted details 1](assets/dext/02.1_dext_extracted_details.png)

![Dext extracted details 2](assets/dext/02.2_dext_extracted_details.png)

![Dext extracted details 3](assets/dext/02.3_dext_extracted_details.png)

![Dext extracted details 4](assets/dext/02.4_dext_extracted_details.png)

### Task 2: Reviewing and Correcting Extracted Information

I explored the line-item extraction and editing workflow.

Dext displayed a validation warning:

> Line item tax is greater than the item tax.

After selecting the line-item extraction option, Dext displayed the item descriptions and amounts. The line-item tax information still needed careful review against the original invoice.

I also opened the Edit Line Items screen and verified that fields such as description, quantity, unit price, net amount, tax, and total could be edited.

I checked the History section to understand the available activity information. It displayed processing and viewing activities. I did not verify whether individual field corrections were recorded in the history.

**Friction and trust issue:**

Although Dext provided editing options and a validation warning, users still needed to understand the warning and compare the extracted values with the original invoice.

**Key observation:** Extraction alone is not enough. Users need clear explanations of discrepancies and an easy way to verify the source information.

### Dext Activity History

![Dext activity history](assets/dext/03_dext_history.png)

## 4. Tool 2: Zoho Expense

### Task 1: Uploading and Extracting Invoice Details

I first explored the standard Add Expense workflow, which involved manually entering expense information.

I then tested the Drag Receipts workflow from the Home section. I uploaded the same sample invoice and observed the scanning process.

Zoho Expense processed the receipt and created an expense record.

**Observed results:**

- Merchant: ABC Office Supplies
- Expense date: 15 December 2026
- Amount: ₹11,800
- Reference number: INV-2026-104
- Category: Office Supplies
- Receipt was attached to the expense record.

The merchant, date, amount, and reference number matched the corresponding information in the sample invoice.

The due date, tax breakdown, and individual line items were not visible in the expense record I reviewed, so I could not verify their extraction.

**Friction and trust issue:**

The receipt-scanning workflow reduced manual entry, but the expense record did not provide enough visible detail to verify the complete invoice breakdown.

Users may still need to open the original document and manually check important financial information.

### Zoho Expense Upload Evidence

![Zoho receipt upload](assets/zoho/01_upload_receipt.png)

### Zoho Expense Details

![Zoho extracted expense details](assets/zoho/02_extracted_expense_details.png)

### Task 2: Reviewing the Expense and Checking Activity History

After the expense was created, I opened its details and explored the History section.

The history showed:

- Receipt added at 02:05 AM.
- Expense created from receipt at 02:07 AM by Zoho Expense.
- Expense updated at 02:11 AM by the user.

This helped me understand the sequence of activities performed on the expense record.

**Friction and trust issue:**

The history provided useful information about the expense creation and subsequent update. However, the details I reviewed did not establish exactly which individual fields had changed or whether the tax breakdown had been validated.

**Key observation:** Automated expense creation is useful, but users also need field-level evidence and clear validation before approving important financial information.

### Zoho Expense Activity History

![Zoho expense history](assets/zoho/03_expense_history.png)

## 5. Comparative Analysis

| Evaluation Area | Dext | Zoho Expense |
|---|---|---|
| Document upload | Supported | Supported |
| Automatic processing | Extracted invoice details | Created an expense from the uploaded receipt |
| Key field extraction | Several fields identified | Merchant, date, amount, and reference identified |
| Financial verification | Net and tax discrepancy observed | Full tax breakdown not visible in the reviewed record |
| Error handling | Displayed a tax validation warning | No equivalent tax warning was verified in my test |
| Human review | Editable line-item fields | Expense details could be reviewed and updated |
| Activity history | Processing and viewing activities observed | Receipt addition, expense creation, and user update observed |

## 6. Key Learnings and Product Opportunities

The testing highlighted three important opportunities for a trustworthy invoice-processing experience.

### 1. Show Evidence Alongside Extracted Information

Users should be able to see where an extracted value came from in the original invoice.

For example, selecting the extracted total should highlight the corresponding amount in the uploaded document.

### 2. Explain Errors Instead of Only Displaying Warnings

A warning should clearly explain what is inconsistent and what the user needs to verify.

For example:

"The extracted tax information does not match the invoice. Please review the tax amount before continuing."

### 3. Keep Users in Control

Users should be able to:

- Review extracted information.
- Correct incorrect values.
- Approve or reject suggested information.
- See what changed and who made the change.

Important financial actions should not happen automatically without the required approval.

## 7. Product Direction

Based on the testing, I would focus on building a trustworthy AI Invoice Review Copilot rather than just another invoice data extraction tool.

The product should:

1. Extract important invoice information automatically.
2. Display source evidence for extracted fields.
3. Identify missing, unclear, or conflicting information.
4. Allow users to correct and approve extracted values.
5. Maintain an understandable activity and correction history.

The main objective is to reduce repetitive manual work without removing human control.

## 8. Limitations of This Teardown

- Both tools were tested using one fictional sample invoice.
- The tests were performed in practice/testing environments.
- The results reflect my observations during these workflows and are not a complete evaluation of either product.
- Some fields, including Zoho Expense's tax breakdown and due date, could not be verified in the screens reviewed.
- I did not verify whether Dext records individual field corrections in its History section.

These limitations should be considered when interpreting the findings.

## 9. Conclusion

Both Dext and Zoho Expense helped reduce parts of the manual document-processing workflow.

However, my testing showed that automatically extracting or creating an expense record does not necessarily mean that the financial information is fully verified.

The biggest product opportunity is to make AI outputs understandable, verifiable, and correctable.

A trustworthy AI workflow should not only tell users what it found. It should also show why the result can be trusted and when human review is required.
