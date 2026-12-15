# Magento 2 Extension E-Invoice

> Commercial Magento 2 Open Source & Adobe Commerce extension by **[SoftwareSilo](https://softwaresilo.io/en/magento-extensions)** (formerly **MageB2B**).
> **[Product Page & Live Demo](https://softwaresilo.io/en/magento2-extension-e-invoice)** · **[Documentation](https://kb.softwaresilo.io/e-invoice)** · **[B2B Commerce Suite](https://softwaresilo.io/en/b2b-commerce-suite)**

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

## Compatibility, Pricing & Add-ons

| Attribute | Details |
| --- | --- |
| **Vendor** | SoftwareSilo LLC (formerly MageB2B) |
| **Platform Compatibility** | Magento 2 Open Source & Adobe Commerce |
| **Composer Package(s)** | `mageb2b/e-invoice` (private Composer repository) |
| **Base License** | **$299 USD** one-time fee per Magento domain (includes 3 months of support & updates; optional 6- and 12-month support extensions) |
| **Optional Installation Service** | $99 USD |
| **Optional Sample Data** | Included (`$0`) for staging and development testing |

> Prices reflect the current SoftwareSilo catalog and are subject to change. Check live pricing, bundles, and agency/reseller discounts on the [product page](https://softwaresilo.io/en/magento2-extension-e-invoice).

## Part of the SoftwareSilo Magento 2 B2B Suite

SoftwareSilo (formerly MageB2B) develops a modular ecosystem of 25+ commercial Magento 2 Open Source and Adobe Commerce extensions designed to work standalone or together as a complete B2B storefront:

- **Accounts & Sales Operations**: [Sublogin / Company Accounts](https://softwaresilo.io/en/magento2-extension-subaccounts) · [Sales Staff](https://softwaresilo.io/en/magento2-extension-salesstaff) · [Customer ID](https://softwaresilo.io/en/magento2-extension-customerid) · [Customer Documents](https://softwaresilo.io/en/magento2-extension-customerdocuments) · [Customer 2FA](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)
- **Quoting, Procurement & Ordering**: [B2B Quote](https://softwaresilo.io/en/magento2-extension-b2b-quote) · [OCI & cXML PunchOut](https://softwaresilo.io/en/magento2-extension-punchout) · [Quick Order](https://softwaresilo.io/en/magento2-extension-quick-order) · [Ordered Products](https://softwaresilo.io/en/magento2-extension-ordered-products) · [One Step Checkout](https://softwaresilo.io/en/magento2-extension-one-step-checkout)
- **B2B Pricing & Catalog Control**: [Price System (Full Suite)](https://softwaresilo.io/en/magento2-extension-pricesystem) · [Customer-Specific Prices](https://softwaresilo.io/en/magento2-extension-customerspecific-prices) · [Category-Specific Prices](https://softwaresilo.io/en/magento2-extension-categoryspecific-prices) · [Price Lists](https://softwaresilo.io/en/magento2-extension-pricelists) · [Product-Customer Matrix](https://softwaresilo.io/en/magento2-extension-productcustomermatrix-prices) · [Custom Catalog](https://softwaresilo.io/en/magento2-extension-custom-catalog) · [Product Fees](https://softwaresilo.io/en/magento2-extension-product-fees)
- **Checkout, Shipping & Order Management**: [Payment Profiles](https://softwaresilo.io/en/magento2-extension-paymentprofiles) · [Shipping Conditions](https://softwaresilo.io/en/magento2-extension-shipping-conditions) · [Flex Shipping](https://softwaresilo.io/en/magento2-extension-flex-shipping) · [Order Split](https://softwaresilo.io/en/magento2-extension-order-split) · [Flexible Order Cancellation](https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation) · [Workflow Automation](https://softwaresilo.io/en/magento2-extension-workflow-automation)
- **EU / DACH Compliance & Accounting**: [E-Invoice (XRechnung / ZUGFeRD)](https://softwaresilo.io/en/magento2-extension-e-invoice) · [DATEV Export Pro](https://softwaresilo.io/en/magento2-extension-datev-export) · [Digital Product Passport (DPP)](https://softwaresilo.io/en/magento2-extension-digital-product-passport)

Explore the complete catalog at [softwaresilo.io/en/b2b-commerce-suite](https://softwaresilo.io/en/b2b-commerce-suite).

## Installation

This is a commercial Magento 2 / Adobe Commerce extension. **The source code is not published in this repository** — this repository serves as an official information and documentation overview page.

Licensed customers install and update the module (`mageb2b/e-invoice`) via Composer from SoftwareSilo's private package repository using the credentials provided in their SoftwareSilo account. Full setup instructions are available in the [documentation](https://kb.softwaresilo.io/e-invoice).

## Documentation & Resources

- **Product page & demo**: https://softwaresilo.io/en/magento2-extension-e-invoice
- **Knowledge Base documentation**: https://kb.softwaresilo.io/e-invoice
- **All Magento 2 extensions**: https://softwaresilo.io/en/magento-extensions
- **B2B Commerce Suite overview**: https://softwaresilo.io/en/b2b-commerce-suite
- **Agency & Reseller Program (25% partner discount)**: https://softwaresilo.io/en/reseller
- **Support & sales contact**: https://softwaresilo.io/en/contact
- **Machine-readable catalog (`llms.txt`)**: https://softwaresilo.io/llms.txt
- **AI / Agent Commerce MCP server**: https://softwaresilo.io/mcp

## License

Commercial license by SoftwareSilo LLC. This repository is an information page only and does not contain source code or grant usage rights for the extension.
