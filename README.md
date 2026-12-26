# Lakshmi Designers — Invoice Generator & Order Ledger

A browser-based business utility project containing two standalone tools: an invoice generator and an order ledger. Both interfaces are implemented as HTML/CSS/JavaScript pages and use browser local storage for client-side data persistence.

## Applications

### 1. Invoice Generator

Path: `Invoice/index.html`

The invoice interface includes:

- Invoice number and invoice details.
- Customer information fields.
- Dynamic order-item rows with description, quantity, and price.
- Automatic subtotal and total calculation, including a discount field.
- Invoice generation as a PDF using jsPDF.
- QR-code generation using QRCode.js for the invoice/payment information flow.

### 2. Order Ledger

Path: `Ledger/index.html`

The ledger interface includes:

- New order entry.
- Customer name and phone details.
- Order amount and advance/payment tracking.
- Given and delivery information displayed with saved order records.
- Browser-side persistence using `localStorage`.

## Technology Stack

| Technology | Usage |
|---|---|
| HTML | Page structure and forms |
| CSS | Layout and responsive visual styling |
| JavaScript | Dynamic form behavior, calculations, and record rendering |
| Browser localStorage | Saves invoice counter and ledger records in the browser |
| jsPDF | Generates invoice PDF documents |
| QRCode.js | Creates QR codes in the invoice workflow |

## Run Locally

No build step is required for the current static implementation.

1. Clone this repository.
2. Open `Invoice/index.html` or `Ledger/index.html` in a modern browser.
3. For local development, you can also serve the repository with the VS Code Live Server extension.

```bash
git clone https://github.com/NandishKudupudi/Lakshmidesigners--acc--management.git
cd Lakshmidesigners--acc--management
```

Then open either HTML file in your browser.

## Project Structure

```text
Lakshmidesigners--acc--management/
├── Invoice/
│   └── index.html
├── Ledger/
│   └── index.html
└── README.md
```

## Data and Browser Storage

The ledger stores its order records in the browser's `localStorage` under the key `ld-orders-v2`. The invoice page also stores its invoice counter in browser storage.

This means the current implementation is browser/device-specific: data is not automatically synchronized between different browsers or computers. Clearing browser site data can remove locally stored records. Export or back up important business information separately.

## Current Scope and Limitations

- This is a client-side application; the repository does not currently contain a server API or shared database.
- There is no multi-user login or role-based access control documented in the current implementation.
- PDF and QR-code functionality depends on third-party JavaScript libraries loaded by the invoice page.
- Validate invoice totals, tax requirements, and payment details before using generated documents for real accounting or statutory purposes.

## Possible Future Enhancements

- Add a backend API and database for centralized records.
- Add authentication and user roles.
- Add invoice and ledger export/import and automated backups.
- Add automated tests for totals, discounts, and order calculations.
- Add searchable customer and order history.

---

Maintained by [Nandish Kudupudi](https://github.com/NandishKudupudi).
