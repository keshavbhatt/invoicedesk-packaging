<p align="center"><img src="icon.png" alt="Invoice Desk" width="128"></p>

# Invoice Desk: offline invoicing and billing for Linux and Windows

Invoice Desk is invoicing software for freelancers and small businesses. Write a quotation or
estimate, turn it into an invoice, record the payments, print a receipt and send a customer
statement. Everything stays on your computer: no sign-up, no upload, no internet needed.

<p align="center">
  <a href="https://snapcraft.io/invoicedesk"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://github.com/keshavbhatt/invoicedesk-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
  <img src="screenshots/badges/flathub.png" alt="Flathub: coming" height="56">
  <img src="screenshots/badges/microsoft-store.png" alt="Microsoft Store: coming" height="56">
</p>

![What was invoiced, received and overdue, and what needs attention](screenshots/store/01-overview.png)

## Install

On any Linux distribution with [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install invoicedesk
```

Start it from the applications menu, or run `invoicedesk`. Updates arrive by themselves.

### AppImage

For a distribution without snap, download `invoicedesk-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/invoicedesk-packaging/releases/latest), then:

```sh
chmod +x invoicedesk-*-x86_64.AppImage
./invoicedesk-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update
itself: download the new file when a release appears.

Flathub and the Microsoft Store (Windows 10 and 11) are coming. This page will say when.

## Features

- **Quotations and invoices** with a live preview beside the form: the PDF you send or print is
  the page you see. Proforma invoices and credit notes too. An accepted quotation becomes an
  invoice in one step; an issued invoice is locked and changed through a credit note.
- **23 templates** from plain to colourful to ruled forms, with your logo, colour, paper size,
  a paid stamp and the columns you want.
- **Tax for your country:** starting values for India, the United Kingdom, Ireland, the EU, the
  United States, Canada, Australia, New Zealand, South Africa, Singapore and Malaysia. GST for
  India with CGST and SGST or IGST, HSN and SAC codes and the total in words; VAT for the UK,
  Ireland and the EU; zero-rated and exempt sales, exports and the reverse charge. Every rate
  and every line of wording can be changed.
- **Payments and receipts:** full and part payments, a numbered receipt for each, and tax a
  customer deducts from a payment, such as TDS in India.
- **Customers:** a page for each with every document and the balance due, and customer
  statements for any period with a running balance.
- **Overview and reports:** invoiced, received, outstanding and overdue; sales by customer and
  by item, a tax summary and outstanding amounts by age. Lists and reports as CSV or PDF.
- **Your records:** several businesses, each in its own data file; backups to one file,
  automatic backups to a folder you choose, and restore on a new computer. CSV import of
  customers and items. Search with Ctrl+K. Light and dark themes.

| | |
|---|---|
| ![Write an invoice beside the page it prints](screenshots/store/02-invoice.png) | ![Every invoice with its status](screenshots/store/03-invoices.png) |
| ![A customer statement with a running balance](screenshots/store/04-statement.png) | ![Sales, tax and outstanding amounts in reports](screenshots/store/05-reports.png) |

## Help

- [Guide](GUIDE.md): your first invoice, quotations, payments, statements, reports and backups.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/invoicedesk-packaging/issues).

## Terms

See [LICENSE](LICENSE). This repository holds the guide, the screenshots and the issue
tracker; the application's source is not published here.
