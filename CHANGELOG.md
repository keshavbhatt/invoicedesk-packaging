# Changelog

All notable changes to Invoice Desk are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - unreleased

### Added

- **Lists as PDF.** Invoices, Quotations and Payments can be exported as a PDF, with the
  filter in view, totals per currency and page numbers.
- **Open a data file.** Add a business from another computer or a backup in Businesses, as a
  copy or where it is.
- **Kind of supply.** An invoice can be an export, a supply to an SEZ, a reverse charge, a
  zero-rated or an out-of-scope supply, as your country's starting values list them, chosen in
  More options. The invoice then charges the tax the way that supply needs, prints the wording
  it needs under the title and, for an export, the country of destination. Under a reverse
  charge the tax the customer pays themselves is shown under the total and left out of it. An
  issued invoice keeps what it printed.
- **Customer country.** A customer can have a country, picked by typing part of its name.
  For a customer abroad the country is printed under the address, and a new invoice suggests
  the kind of supply that may apply, without changing anything until you choose it.
- **More countries.** Starting values for the United States, New Zealand, Ireland, South
  Africa, Singapore and Malaysia: currency, paper size, financial year, tax rates,
  document wording and how long to keep records. The country list is in alphabetical order.
- **Zero-rated and exempt sales kept apart.** A 0% rate prints under its own name, such as
  Zero-rated, Exempt or GST-free, in the totals and in the tax report, instead of all of them
  reading "VAT 0%".
- **Statement under the title.** A business that charges no tax, such as one under India's
  composition scheme or a small business exemption, can print its statement under the title of
  every invoice, credit note, proforma invoice and quotation. An issued document keeps the
  statement, the reverse charge line and the signature line it was issued with, so a reprint
  matches the original after you change them in Settings.
  When you start and say you do not charge tax, the app asks why (in India: not registered,
  the composition scheme, or exempt sales only) and sets the document title and the statement
  for you.
- **Tax status.** Settings, Documents has a Tax status choice for India, the UK, Australia,
  Canada and the EU (where it offers the small business exemption). Changing it shows what
  will change, then sets the invoice title, the statement under the title and the reverse
  charge line. Draft invoices take the new title; issued ones keep
  theirs. The invoice editor warns, without stopping you, when a document adds tax but its
  statement says the business does not collect any.
- **Late credit notes.** A credit note dated after the limit in Settings, Documents (in India,
  30 November after the invoice's financial year) shows a warning while you write it. You can
  still issue it.
- **Page numbers.** A document, statement or report that runs to more than one page prints
  "Page 1 of 3" at the foot of each page.
- **The application window.** A sidebar with the sections of the app: overview, invoices,
  quotations, payments, customers, items and services, reports and settings.
- **Tax deducted by a customer.** When a customer holds back tax from a payment, such as TDS in
  India, enter it beside the amount received. It settles the invoice without being counted as
  money received, and shows on the receipt, the statement, the Payments list and its CSV. Name
  the tax in Settings, Documents to get the field.
- **Document templates.** 23 templates to print invoices and quotations in, from plain to
  colourful to ruled forms. Try any of them on your own latest invoice before choosing it, and
  set the text size and the logo size for each.
- **Import from CSV.** Bring customers and items in from a spreadsheet or another program. The
  app shows what will be added and which rows it leaves out; nothing already there is changed.
- **States for India.** Pick your state and a customer's state from a list. "Maharashtra", "MH"
  and "27" all mean the same state, so CGST and SGST or IGST is chosen correctly however the
  state was typed. The invoice editor says which applies and why, a GSTIN fills the state, and
  the printed invoice shows each state with its code.
- **Payment receipts.** Every payment gets a receipt number. Open "Receipt" beside a payment
  to print it or save it as a PDF; it lists the invoices the money was set against.
- **Search.** Press Ctrl+K and type a name, a number, a reference or an amount to find a
  customer, a document, a payment or an item.
- **Date and place of supply.** More options in the invoice editor has a date of supply and,
  for India, the place of supply of that one invoice when it differs from the customer's state.
- **Total in words.** An invoice for India also prints its total in words, in lakh and crore.
- **Light and dark themes** that follow the system.
