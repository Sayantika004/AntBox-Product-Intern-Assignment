# 03 – PRD and Strategy

## 1. Product Overview

**Product Name:** InvoiceTrust AI

**What is the product?**

InvoiceTrust AI is a simple tool that helps small businesses read and review vendor invoices. It extracts important details, highlights information that may be incorrect, and lets a person check and correct the details before approval.

**Problem**

Reviewing invoices manually takes time. People have to read invoice details, enter amounts and check calculations. AI can make this work faster, but users may lose trust if it extracts incorrect information.

**Proposed solution**

InvoiceTrust AI will:
- Read basic details from an uploaded invoice.
- Show the extracted information for the user to check.
- Highlight missing or mismatched details.
- Let the user correct information.
- Save the corrections and review status.

The product will assist the user. It will not make payments automatically.

## 2. Target Segment and Job-to-Be-Done

**Target users:** Finance and Operations Managers in small and medium-sized businesses who regularly check vendor invoices.

**Job-to-Be-Done:**

“When I receive a vendor invoice, I want the important details to be extracted and checked, so I can review it quickly and correct mistakes before approving it.”

**Main user needs**
- Spend less time entering invoice details.
- Find missing or incorrect information.
- Correct extracted details easily.
- Review the invoice before approval.

**Research note:** The Part A survey received 21 responses, mostly from students. Therefore, the results are early feedback and may not represent the needs of SMB Finance and Operations Managers.

## 3. Sprint Scope – Three Features

The product will focus on three features that can be built as a simple prototype in four weeks.

### Feature 1: Upload and Read Invoice

- User uploads an invoice.
- The system extracts vendor name, invoice number, invoice date, due date, subtotal, tax and total.
- The extracted details are displayed on the screen.

### Feature 2: Check and Highlight Errors

- Check whether important fields are missing.
- Check whether subtotal plus tax matches the total.
- Highlight fields that are unreadable or do not match.
- Show a simple message explaining what needs checking.

### Feature 3: Edit and Approve

- User can edit incorrect details.
- User can mark the invoice as reviewed or approved.
- The system saves the corrected details and the review status.
- A simple history shows what was changed.

**Important:** Approval in this prototype is only a status inside the app. The app will not make real payments.

## 4. Anti-Roadmap – Four Features Not Included

These features will not be built in the first four weeks.

| Feature not included | Reason |
|---|---|
| Automatic invoice payment | A wrong payment can cause financial loss. A person must approve it. |
| Accounting software integration | It will take extra time and is not needed to demonstrate the main idea. |
| Advanced reports and dashboards | The first priority is to make invoice checking simple and reliable. |
| Support for every language and invoice format | Start with common digital invoices and improve support later. |

## 5. AI Failure Matrix

An AI Failure Matrix explains what the app should do when the AI is unsure, makes a mistake or faces a risky situation.

| Situation | What the user sees | What the app does | What it records |
|---|---|---|---|
| **1. Invoice is unclear** | “We couldn't read this detail. Please enter it manually or upload a clearer invoice.” | Highlights the unclear field and waits for the user to correct it. | Whether the user corrected the field. |
| **2. Details do not match** | “The subtotal and total do not match. Please check the invoice.” | Shows the values and asks the user to check them. It does not mark the invoice as approved. | Whether the user fixed the mismatch. |
| **3. User corrects the AI** | “Your correction has been saved.” | Saves the corrected value instead of the AI suggestion. | Original value, corrected value and time of change. |
| **4. Payment or other important action** | “Please get approval from an authorised person before continuing.” | Does not make any payment. Keeps the invoice waiting for human approval. | Whether the invoice was approved or rejected. |

### Simple rules for handling AI mistakes

1. If the AI cannot read something, ask the user to check it.
2. If invoice amounts do not match, show a warning.
3. Let the user correct any wrong information.
4. Never make a payment automatically.

## 6. Four-Week Plan

| Week | Work to complete |
|---|---|
| Week 1 | Create the invoice upload screen and display extracted invoice details. |
| Week 2 | Add checks for missing details and incorrect totals. |
| Week 3 | Add editing, approval and a simple history of changes. |
| Week 4 | Test the complete prototype, fix issues and prepare the demo. |

## 7. How We Will Know the Prototype Works

The prototype will be considered successful if a user can:

- Upload an invoice.
- See the extracted details.
- Identify a missing or incorrect value.
- Correct the value.
- Mark the invoice as reviewed or approved.
- See the correction in the history.

These are proposed prototype checks, not results from a completed product.

## 8. Research and Testing Limitations

- The Part A survey had 21 responses, and most respondents were students. The findings are exploratory and do not represent all SMB Finance and Operations Managers.
- Part B testing was done with Dext and Zoho Expense using the same fictional invoice. The observations apply to those test sessions only.
- InvoiceTrust AI is a proposed product. Its features still need to be tested with people who regularly review business invoices.
- The prototype will use fictional invoice information and will not make real payments.

---

**File name:** `03_prd_and_strategy.md`  
**Assignment section:** Part C – Decide what to build, and what not to  
**Marks:** 20
