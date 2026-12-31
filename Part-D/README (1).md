# Part D – InvoiceTrust AI Prototype

## 1. Project Overview

**InvoiceTrust AI** is an AI-assisted invoice review workflow created using UiPath Studio and Maestro. It is designed to help Finance and Operations teams extract information from vendor invoices, compare invoice details with purchase-order records, identify discrepancies, and request human review before communicating a review outcome.

The prototype uses two AI agents:

- **Data Extraction Agent:** Reads the invoice email content and extracts relevant invoice details.
- **Discrepancy Investigation Agent:** Compares the extracted invoice information with purchase-order data and identifies possible mismatches.

The workflow also includes a Quick Form for human review and an email-generation step.

## 2. Workflow

The Invoice Processing Flow follows this sequence:

1. **Email Received:** Receives an invoice email through the configured Gmail connection.
2. **Data Extraction Agent:** Extracts invoice details from the email body.
3. **Script:** Structures the extracted information for the next workflow steps.
4. **Query Entity Records:** Retrieves the relevant purchase-order information.
5. **Vendor Name Check:** Checks whether the invoice vendor matches the purchase-order vendor.
6. **Discrepancy Investigation Agent:** Investigates invoice and purchase-order differences.
7. **Decision:** Determines whether the workflow needs human review.
8. **Quick Form:** Allows a reviewer to inspect the discrepancy, enter a corrected amount and reviewer comment, and choose an action.
9. **Email Draft Agent and Reply to Email:** Prepare and send the configured review-outcome email.

The workflow is intended to support invoice review. It does not make payments.

## 3. Workflow Screenshots

The following screenshots show the UiPath workflow and its main components.

### Complete Invoice Processing Workflow

![Complete Invoice Processing Workflow](./assets/01_Workflow.png)

### Data Extraction Agent

![Data Extraction Agent](./assets/02_DataExtraction%20Agent.png)

### Discrepancy Investigation Agent

![Discrepancy Investigation Agent](./assets/03_DiscrepencyInvestigation%20Agent.png)

### Quick Form – Human Review

![Quick Form](./assets/04_QuickForm.png)

### Successful Debug Execution

![Successful Debug Execution](./assets/05_SucessfulDebuggingExecution.png)

### Generated Review Email

![Generated Review Email](./assets/06_Generated%20Email.png)

These screenshots are evidence of the workflow configuration and a sample debug run in UiPath Studio. They do not represent a public deployment.

## 4. Download and Import the UiPath Project

The UiPath project file is provided in this folder:

**Project file:** `InvoiceTrust AI.uis`

To inspect the project:

1. Open the `InvoiceTrust AI.uis` file in this GitHub folder.
2. Download the file to your local device.
3. Open **UiPath Studio**.
4. Select the **Import** option.
5. Choose the downloaded `InvoiceTrust AI.uis` file and complete the import.
6. Open the imported project in UiPath Studio.
7. Open the project's email/Gmail connection configuration.
8. Replace the existing email connection with your own authorised Gmail connection.
9. Check and configure any other required resources, including the purchase-order data source and agent connections, for your environment.
10. Run the workflow using sample invoice data.

**Important:** Use your own authorised connections and credentials. Do not expect the original owner's Gmail connection or other private resources to be available in your environment. The project may require additional environment-specific configuration before it can run successfully.

## 5. Demo Video

A screen recording of the prototype demonstration is provided here:

**Demo video:** [Watch the InvoiceTrust AI screen recording](https://drive.google.com/file/d/1U65tqrD1u7gWs_PgnWkgKZek1clX-3jW/view?usp=drive_link)

Before submission, make sure the video link is accessible to reviewers without requiring them to request permission.

## 6. Testing Evidence

The screenshots include a successful debug execution in UiPath Studio. The execution trace shows completed workflow steps, including the Data Extraction Agent and Discrepancy Investigation Agent.

The generated email screenshot is included as an example of the workflow's email output. It also shows a sample case in which a vendor-name mismatch remains unresolved while the reviewer action is shown as approved. This is a limitation in the current demonstration: the approval logic and email wording should be tightened so that an unresolved critical discrepancy cannot be presented as an ordinary approval without an explicit, justified override.

## 7. Limitations and Current Status

The following limitations should be considered when reviewing this prototype:

1. **No public live application:** The prototype is a UiPath Studio/Maestro workflow. It is not a standalone public web app or public Figma prototype.
2. **No public no-login access:** A reviewer needs a compatible UiPath environment and the required account permissions to import and run the project. The GitHub file and demo video are the available review materials.
3. **Connections must be configured:** The reviewer must replace the email/Gmail connection with their own authorised connection and configure the other required resources.
4. **Environment dependency:** The workflow depends on UiPath agents, the configured email connection, and purchase-order data. These resources may need to be recreated or mapped in the reviewer's environment.
5. **Evidence and citations:** The current screenshots do not demonstrate inline source citations or field-level links from every extracted value back to the original invoice.
6. **Audit history:** The screenshots show a debug execution trace and a human-review form. They do not establish that a persistent, user-facing audit log or trust score is implemented and updated after every correction.
7. **Approval safety:** The sample generated email shows an approval despite an unresolved critical vendor mismatch. This needs correction and further testing before the workflow is used for real invoice decisions.
8. **Test data only:** The prototype has been demonstrated with sample invoice and purchase-order data. It has not been validated for production accounting or payment processing.
9. **No payment execution:** The workflow does not initiate or execute vendor payments.

## 8. Status

**Current status:** UiPath workflow created and debug-tested with sample data. The `.uis` project file and supporting screenshots are included in this repository. Public deployment as a no-login clickable web prototype has not been completed.

This submission documents the implemented workflow and its current limitations. It should not be interpreted as a production-ready invoice processing system.
