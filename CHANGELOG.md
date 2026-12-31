# Changelog

All notable changes to this template are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the template adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] 2026-12-31

The invoice and the delivery note print the notes the shop wrote for the customer, and the invoice prints every payment part of an order. Needs Thelia core 3.5.0, whose Twig function `order_customer_notes` reads the notes and whose `order_payment_part` loop lists the payment parts: with an older core the two documents fail to render.

### Added
- The picking slip (`preparation.html.twig`): one block per order, with the order reference and its Code 128 barcode, the date and the customer name, and for each physical line a tick box, the product and combination references, the title, the combination attributes and the quantity. No price, no total, no billing address. Virtual products and services are left out, the components of a bundle are listed under their bundle, and an order with nothing to pick says so. A module can write a storage location in a column through the hook `preparation.product-location` (same parameters as `delivery.product-list`), a column that only appears when a hook writes something; the lines a module located come first, sorted by their location, then the others by product reference and combination reference. A reference Code 128 cannot encode (a character outside ASCII) is printed without barcode. The slip is in the default language of the shop, in English and French; the other languages fall back to English. Needs Thelia 3.5.0, whose core carries the `barcode_code128` Twig function and the picking slip service.
- The invoice names the sales representative who placed the order on behalf of the customer ("Placed by", in English, French and German), read from `PLACED_BY_ADMIN_NAME` of the `order` loop. Nothing changes for an order the customer placed, nor with a core that does not publish it.
- The invoice prints the notes of the order that an administrator marked visible to the customer, under the delivery module, and the delivery note prints them in a block of their own after the delivery module. Nothing is printed for an order without such a note; an internal note is never printed. The text keeps its line breaks and is escaped.
- The label "Notes:" in English, French, German, Spanish, Italian, Dutch, Hungarian, Russian, Turkish and Persian (`translations/` and, where the language has one, `I18n/`); the other languages fall back to English.
- The label "Paid by %module%" in German, English, Spanish, French, Italian and Dutch.
- `quote.html.twig`, the document of a negotiated quote, laid out like the invoice: the lines with their catalogue and negotiated prices, the discount, the postage, the totals, the message of the shop, the validity date, the addresses copied when the quote was sent and the reverse charge mention when the buyer owes the VAT. Thelia core renders it from 3.5 on; an older core never asks for it.
- Its labels in English, French and German.
- `supplier_order.html.twig`, the purchase order sent to a supplier: shop and supplier blocks, number, dates, the lines (supplier reference, product, quantity, unit price, expected date, total) with a table header repeated on each page, the total without tax, the payment terms and, when the order answers a customer order, its reference. Nothing of the end customer is printed. Thelia core renders it with the variables `supplier_order`, `supplier`, `lines` and `totals`; an older core never asks for it.
- Its labels in English, French and German.

### Changed
- The invoice prints every instant means that paid part of the order, read from the payment parts of the core: a credit note keeps its line with its number, and any other means (the customer credit of CreditAccount, a gift card) gets a line "Paid by" with its module and amount. The line "Balance paid by" gives the amount of the primary part, so it is right when an order is paid by a credit note and another means together. The total does not change, and an order paid with one payment module prints the invoice it always printed.
- The package requires `thelia/core` `^3.5`.
- The legal identifiers of the shop moved from `invoice.html.twig` to the include `legal_identifiers.html.twig`, shared by the invoice and the quote. The invoice prints the same text.

### Changed
- The credit note writes the quantity of a line as the order sold it, with its decimals and its unit ("1,25 kg" in French, "2" for a line sold by the piece), through the `format_quantity` filter, as the invoice does. The decimals and the unit come from the `credit-note-detail` loop of CreditNote 5.1; with an older CreditNote the quantity is written as a whole number, as before.

## [1.5.0] 2026-11-19

The invoice and the delivery note show the components of a product bundle. Needs Thelia core 3.4, which stores bundles (`LINE_TYPE` and `PARENT` on the `order_product` loop).

### Added
- The invoice prints the components of a bundle under its line, indented, with their quantity, their title and the mention "Included in the bundle". The bundle line keeps its price and its taxes, the components print no price and no tax, and the totals do not change.
- The delivery note prints the components of a bundle under its line, indented, with the quantity to pack. The bundle line is a header without quantity. A delivery note of one shipment prints the header of each bundle that has components in the shipment.
- The label "Included in the bundle" in every language of the template.
- The hooks of each line (`invoice.product-list`, `invoice.order-product`, `delivery.product-list`, `delivery.order-product`) are called for each component too, with the same parameters as for a classic line, inside the component row.

### Changed
- The package requires `thelia/core` `^3.4`, the version that carries the quantity decimals and units the templates print.
- A component whose `PARENT` matches no bundle line of the order is printed flat like a classic line, in the order of the order lines.
- Each component is printed under its own bundle, whatever the order of the line ids, and no longer as a product with a price of 0 in the flat list of the order lines. An order without bundle prints as before.

## [1.4.2] 2026-11-19

The invoice prints the credit notes that paid an order. Needs Thelia core 3.3.

### Added
- The invoice of an order paid with credit notes prints, under its total, one line "Paid by credit note" per credit note with the amount it paid, then the balance left to the payment module when there is one. The total of the invoice does not change. Needs the CreditNote module 5.0 (`order-credit-note` loop); without the module installed and active the invoice prints as before and the loop is not called.
- The labels "Paid by credit note %ref%" and "Balance paid by %module%" in German, English, Spanish, French, Italian and Dutch.

## [1.4.1] 2026-10-29

Packaging fix of 1.4.0. Needs Thelia core 3.3.

### Fixed
- The package requires `thelia/core` `^3.3`, and `template.xml` carries the version number. 1.4.0 was published with `^3.2` and the 1.3.0 number.

## [1.4.0] 2026-10-29

The delivery note can print one shipment of an order. Needs Thelia core 3.3.

### Added
- `delivery.html.twig` accepts a `shipment_id` variable. When it is given, the note lists only the lines that shipment carries, with the quantity it carries, and prints the shipment reference and its tracking number under the order reference. Without it, the note prints the whole order as before.
- `invoice.html.twig` and `credit-note.html.twig` print a "Group discount X % already included" line when the order froze a customer group discount, and set the amounts without tax in bold when the group shows its prices without tax. Needs a Thelia core that freezes the customer group on the order; an older core keeps the taxed display.

## [1.3.0] 2026-10-11

The invoice prints the legal invoice number. Works with Thelia core 3.2.

### Added
- The invoice prints, under the reference of each line, the GTIN and the manufacturer part number of the item as they were when the order was placed. Nothing is printed for a line that has neither. The part number needs a core that freezes it on the order line; with an older core the GTIN alone is printed.
- English and French labels of the two codes.
- The delivery note prints the delivery day the customer asked for, and the time slot when there is one. A core that does not store a requested day prints nothing.
- The reverse charge mention and the customer VAT label are translated in every language of the template.

### Changed
- The invoice prints the legal invoice number the core allocates when the order is paid (`order.invoice_ref`) instead of `FA` followed by the order reference. The credit note quotes the same number as the original invoice, and now quotes one for an order that has none allocated.
- An order that has no invoice date yet (not paid, or cancelled before payment) prints no invoice number, instead of a number that would change at payment.
- An order that has an invoice date but no `invoice_ref` keeps printing `FA` followed by the order reference. That is the case of every order of a shop that never switched on `invoice_ref_auto`.

**Before updating a shop that already issued invoices.** Re-downloading a PDF renders it again, so an order paid while the core was already allocating numbers would swap the `FA…` it was invoiced under for its `invoice_ref`. Set the configuration variable `pdf_invoice_ref_from` to a date (`YYYY-MM-DD`): an order invoiced before that date keeps printing `FA…`, an order invoiced on or after it prints its `invoice_ref`. Without the variable, every order that has an `invoice_ref` prints it.

### Fixed
- The postage tax rate of a postage quoted in whole cents is printed as the rate of its rule (20 %, not 19.9 %), and a rate that is not a half point (2.1 %) is no longer rounded to one.

## [1.2.0] 2026-09-22

The credit note becomes the fourth document of the template.

### Added
- `credit-note.html.twig`, the printable credit note of the CreditNote module: the credit note reference and its accounting number, the order and the original invoice it refunds, the customer number, the credit note type, the store imprint and legal identifiers, the invoice address frozen on the credit note, one row per refunded line with its unit prices and tax rate, the taxes gathered by rate, the discount when there is one, and the totals the module stored. The document is printed in the language the module asks for (`document_locale`, the language its customer prefers), otherwise in the language of the refunded order; the module may also hand over the title of the credit note type in that language (`credit_note_type_title`).
- Hooks of the credit note document, every one of them handed the credit note id: `credit-note.css`, `credit-note.header`, `credit-note.footer-top`, `credit-note.imprint`, `credit-note.information` (block, `title` and `value` fragments), `credit-note.after-information`, `credit-note.after-addresses`, `credit-note.detail`, `credit-note.after-detail`, `credit-note.after-products`, `credit-note.notice`, `credit-note.after-summary`.
- English, French, German, Spanish, Italian and Dutch labels of the credit note document.

### Fixed
- The English catalog lacked the "Postage without tax" label the invoice prints.

## [1.1.0] 2026-09-16

### Added
- `order_return.html.twig`, the return document a customer slips into the parcel.

### Changed
- Requires Thelia core 3.1 and TwigEngine 1.0.9.
- The invoice and the delivery note are printed in the language of the order, not in the language of whoever prints them.

## [1.0.0] 2026-08-24

First release of the Twig template, rendered by dompdf.

### Added
- `invoice.html.twig` and `delivery.html.twig`, ported from the Smarty template of Thelia 2.
- The store legal identifiers (SIRET, APE code, VAT number, EORI, exemptions, free-text mentions) on both documents, and the legal identifiers of the invoice address on the invoice.
- The customer discount rate on the invoice.
- Translation catalogs of the `pdf` domain for the Twig `trans` filter.

### Changed
- The store imprint is printed once, next to the document information, and the running footer is condensed to a single line, to keep the printed page count down.

[1.6.0]: https://github.com/thelia-templates/pdf/releases/tag/1.6.0
[1.2.0]: https://github.com/thelia-templates/pdf/releases/tag/1.2.0
[1.1.0]: https://github.com/thelia-templates/pdf/releases/tag/1.1.0
[1.0.0]: https://github.com/thelia-templates/pdf/releases/tag/1.0.0
