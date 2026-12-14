# Hub import tests

Test projects for importing into Camunda Hub through the import deep link. Each folder holds one
test case.

| Folder | Content |
|---|---|
| [`mortgage-application-idp/`](mortgage-application-idp/) | Mortgage application document check: a draft IDP Blueprint |

## Mortgage application document check

A draft Camunda Blueprint for intelligent document processing (IDP). It shows how classification and
unstructured extraction work together in one process, with business rules and human review around
them.

> [!IMPORTANT]
> **Requires Camunda 8.11 or later.** Its IDP templates are built on version 3 of the IDP base
> templates, which first ship with 8.11. They can't be loaded on 8.10 or earlier.

An applicant uploads a mortgage application package. The process sorts the documents, reads them,
checks that the package is complete and that the documents agree with each other, and then either
hands the application to underwriting or asks a person to review it.

### How the process works

1. **Mortgage application received.** The start form collects the applicant's name, the loan amount,
   the property postcode, and the documents as PDFs.
2. **Process each document.** Every uploaded file runs through these steps in parallel:
   - **Classify document** decides which of the five document types it is.
   - When the model is unsure (`LOW` confidence or `UNCLASSIFIED`), **Confirm document type** asks a
     person to pick the type. They see a preview of the document and the model's reasoning.
   - **Extract document data** sends the file to the matching **Extract …** task, which reads its
     fields.
   - A failed IDP call doesn't stop the process. A failed classification goes to
     **Confirm document type**; a failed extraction continues without data, and the checks report
     the fields that couldn't be read.
3. **Check documents complete** (DMN) lists the required document types that are missing.
   **Request missing documents** asks for them, and the new files go through step 2. Documents from
   earlier rounds are kept.
4. **Compare documents** (a FEEL script) checks the documents against each other. For example, it
   checks that the names match the ID, the ID hasn't expired, net pay matches the salary deposit on
   the bank statement, and the valuation is for the right property. When a type was uploaded more
   than once, the newest document counts.
5. **Find application issues** (DMN) turns failed checks into a list of issues.
6. With no issues, the application goes to **Hand over to underwriting**, a placeholder for your own
   loan system. With issues, **Review application** shows them to a reviewer, who approves, asks for
   more documents, or rejects.

### Document types and extracted fields

| Document | Classifier value | Extracted fields |
|---|---|---|
| Identity document | `ID` | `fullName`, `dateOfBirth`, `idDocumentKind`, `documentNumber`, `issuingCountry`, `expiryDate` |
| Pay stub | `PAY_STUB` | `employeeName`, `employerName`, `payPeriodStart`, `payPeriodEnd`, `payDate`, `grossPay`, `netPay`, `currency` |
| Bank statement | `BANK_STATEMENT` | `accountHolderName`, `bankName`, `statementPeriodStart`, `statementPeriodEnd`, `closingBalance`, `currency`, `salaryDeposits`, `returnedPayments` |
| Employment letter | `EMPLOYMENT_LETTER` | `employeeName`, `employerName`, `jobTitle`, `employmentStartDate`, `contractType`, `probationEndDate`, `annualGrossSalary`, `letterDate` |
| Property valuation | `PROPERTY_VALUATION` | `propertyAddress`, `propertyPostcode`, `valuationDate`, `marketValue`, `currency`, `valuerName`, `materialConcerns` |

Every extraction prompt follows the same rules: dates as `YYYY-MM-DD`, amounts as plain numbers,
names in upper case without titles or middle names, and `null` when a value isn't in the document.
**Compare documents** relies on these rules to compare values across documents.

### Issues the reviewer sees

| Issue | When |
|---|---|
| `MISSING_FIELDS` | A required field could not be read |
| `NAME_MISMATCH` | Names differ between the ID, pay stub, bank statement and employment letter |
| `APPLICANT_NOT_ID_HOLDER` | The name in the start form doesn't match the ID |
| `ID_EXPIRED` | The ID has expired |
| `PAY_STUB_OLD` | The latest pay stub is more than 60 days old |
| `NO_SALARY_DEPOSIT` | The bank statement shows no salary from the employer |
| `INCOME_MISMATCH` | Net pay and the salary deposit differ by more than 5% |
| `EMPLOYER_MISMATCH` | The pay stub and employment letter name different employers |
| `NOT_PERMANENT` | The employment is not permanent |
| `ON_PROBATION` | The applicant is still on probation |
| `RETURNED_PAYMENTS` | The bank statement shows returned or bounced payments |
| `PROPERTY_MISMATCH` | The valuation is for a different postcode |
| `HIGH_LTV` | The loan is more than 80% of the property value |
| `VALUATION_CONCERNS` | The valuer notes defects or risks |

These checks prepare an application for underwriting. They are not a credit decision.

### What's in the project

The folder holds the files individually, and
[`mortgage-application-idp.zip`](mortgage-application-idp/mortgage-application-idp.zip) bundles the
ones Hub imports:

| File | Purpose |
|---|---|
| `MortgageApplicationDocumentCheckProcess.bpmn` | The process |
| `Classify mortgage documents.json` | IDP classification template |
| `Extract identity document.json`, `Extract pay stub.json`, `Extract bank statement.json`, `Extract employment letter.json`, `Extract property valuation.json` | IDP unstructured extraction templates |
| `check-documents-complete.dmn` | Which required documents are missing |
| `find-application-issues.dmn` | Which failed checks become issues |
| `mortgage-application-start.form` | Start form: applicant data and document upload |
| `confirm-document-type.form` | Reviewer picks the type when classification is unsure |
| `request-missing-documents.form` | Upload of missing documents |
| `review-application.form` | Reviewer decision when checks find issues |
| `README.md` | Setup and run instructions for the Blueprint |
| `Mortgage application document check tests.json` | The 8 test cases for Hub's **Test cases** panel. A copy of the scenario file in `test/` |

The folder also has:

| File | Purpose |
|---|---|
| `test/` | Camunda Process Test suite: 8 cases, the IDP tasks mocked, no LLM or cluster needed (`cd test && mvn test`) |
| `variables.schema.json` | The process variables, described in the `camunda-8-tutorials` schema format |
| `camunda-example.json` | Runnable-example manifest, in the `camunda-8-tutorials` format |
| `docs/` | Diagram image used by the manifest |
| `sample-documents/` | Synthetic sample PDFs with expected values |

All six IDP tasks use the **Camunda-provided LLM** through the OpenAI-compatible provider, and the
**multimodal** extractor: the model reads each document itself, so no OCR service is needed.

### Try it

1. Import the project into Hub. Open this link with your Hub host, and pick a workspace and project
   in the dialog:

   ```text
   https://<hub-host>/import/resources?source=https%3A%2F%2Fraw.githubusercontent.com%2Freiballa%2Fhub-import-tests%2Fmain%2Fmortgage-application-idp%2Fmortgage-application-idp.zip&title=Mortgage%20application%20IDP
   ```

   Use a workspace without earlier copies of these forms. Hub looks up the start form by its id
   across the whole workspace, and shows no start form if it finds more than one.
2. Download the [sample documents](mortgage-application-idp/sample-documents/).
3. Open the diagram, deploy it, and start it from the run dialog. Fill in the start form with the
   values from the set's `applicant.json` and upload its PDFs. Add the variable `checkDate` if the
   dialog lets you, so the fixed sample dates don't count as too old.

| Sample set | What happens |
|---|---|
| `happy-path/` | All checks pass. Ends in **Ready for underwriting** without any user task |
| `needs-review/` | Net pay doesn't match the salary deposit, and the employment is fixed-term. Opens **Review application** with `INCOME_MISMATCH` and `NOT_PERMANENT` |
| `incomplete/` | The bank statement is missing. Opens **Request missing documents**. Upload `happy-path/bank-statement.pdf` to continue |

The sample documents are fictional. The identity document uses the public-domain specimen German ID
card of the fictional Erika Mustermann. See
[`ATTRIBUTION.md`](mortgage-application-idp/sample-documents/ATTRIBUTION.md).

### Status

This is a draft for evaluation. Still open:

- **Multimodal with the Camunda-provided LLM.** When the document store can create a link, the
  connector sends the PDF to the model as a link, which the endpoint may not accept. If
  **Classify document** fails with a file error, switch the six tasks' text extraction provider to
  `pdfBox`. The sample PDFs have a text layer, so they work with it.
- **No Test Studio test file** yet. Test Studio can't mock the IDP connectors, and a live run needs
  the sample PDFs uploaded, so the headless `mvn test` suite covers the paths for now.
- **Not on the Marketplace** yet.

## Import deep link

Hub opens its Import dialog from this URL:

```text
https://<hub-host>/import/resources?source=<url-encoded raw file URL>&title=<name>
```

- The path goes straight after the host, not under `/org/<id>`.
- `source` takes raw file URLs, URL-encoded. Separate several with commas. A zip is unpacked, and
  every connector template in it is published.
- The dialog asks for the target workspace and project.
- The Marketplace integration must be on in Hub's configuration. It is on by default.
