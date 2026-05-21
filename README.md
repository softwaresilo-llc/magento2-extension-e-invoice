# Magento 2 Extension E-Invoice

This Magento 2 Extension generates electronic invoice data from Magento invoices and credit memos. It is built for merchants that need structured invoice output for European B2B and B2G processes instead of only sending a regular PDF invoice.

E-invoicing is usually not a design feature. It is an operations and compliance topic. The extension helps Magento create, validate, store, and expose e-invoice documents close to the normal invoice workflow.

## What it is used for

- Generate structured e-invoice files from Magento invoices
- Support common European invoice formats such as XRechnung, ZUGFeRD, and Factur-X
- Handle invoice and credit memo e-invoice workflows
- Track generation and validation status in Magento admin
- Store generated invoice files with the related Magento document
- Let customers download e-invoice documents from the account area
- Support queued, cron-based, and manual generation flows
- Provide API-based access for connected accounting or ERP processes

## Typical Magento 2 use cases

- German B2B shops preparing for e-invoice requirements
- B2G or public-sector customers that require structured invoice files
- EU merchants that need EN 16931 based invoice data
- Shops that want PDF invoices and structured e-invoice files to stay connected
- Accounting teams that need status visibility when invoice generation fails
- Operations teams that want generation, validation, storage, and download in Magento

## Feature overview

E-Invoice connects Magento invoice creation with structured electronic invoice output. Depending on the configuration, invoices can be generated immediately, processed later, or triggered manually.

The extension focuses on the parts that matter in real Magento operations: format selection, seller identity, payment terms, invoice and credit memo handling, validation, status tracking, document storage, customer downloads, and integration points for external systems.

## Screenshots

### E-invoice admin overview

![Magento 2 E-Invoice admin overview](screenshots/e-invoice-admin-overview.png)

Admins can review generated e-invoice records and see their current state without leaving Magento.

### Invoice validation view

![Magento 2 E-Invoice invoice validation](screenshots/e-invoice-admin-invoice-view-validation.png)

Invoice views can show generation and validation details, which helps teams identify document issues before they reach the customer.

### Credit memo e-invoice view

![Magento 2 E-Invoice credit memo view](screenshots/e-invoice-admin-creditmemo-view.png)

Credit memo workflows can be handled alongside invoice workflows instead of being treated as a separate manual process.

### Format configuration

![Magento 2 E-Invoice format configuration](screenshots/e-invoice-config-formats.png)

Format settings define which structured invoice output Magento should create for a store or business process.

### XRechnung configuration

![Magento 2 E-Invoice XRechnung configuration](screenshots/e-invoice-config-xrechnung.png)

XRechnung settings support German and public-sector invoice requirements where structured XML output is expected.

### ZUGFeRD and Factur-X configuration

![Magento 2 E-Invoice ZUGFeRD and Factur-X configuration](screenshots/e-invoice-config-zugferd.png)

ZUGFeRD and Factur-X settings help combine structured invoice data with PDF-based invoice workflows.

### Validation and error handling

![Magento 2 E-Invoice validation and error handling](screenshots/e-invoice-config-validation-error-handling.png)

Validation and error behavior can be configured so teams know how failed or incomplete documents should be handled.

### Customer invoice download

![Magento 2 E-Invoice frontend invoice download](screenshots/e-invoice-frontend-invoice-download.png)

Customers can download invoice documents from their account area when the generated files are available.

### Generation modes

![Magento 2 E-Invoice generation modes](screenshots/e-invoice-generation-modes.png)

Generation modes let merchants choose between immediate, queued, scheduled, or manual handling depending on their order volume and accounting process.

### Status tracking

![Magento 2 E-Invoice status tracking](screenshots/e-invoice-status-tracking.png)

Status tracking makes it easier to see whether invoice data was created, validated, stored, or needs attention.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-e-invoice
- Documentation: https://kb.softwaresilo.io/e-invoice
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
