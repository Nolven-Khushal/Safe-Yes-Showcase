<p align="center"><img src="screenshots/logo.png" alt="Nolven" width="110"></p>

<h1 align="center">Safe Yes</h1>
<h3 align="center">Know before you give credit.</h3>

> **This is a showcase.** The source code is private, and every screen, clip and video here uses **invented sample data**: made-up customers, bills and payments. It is a proof of concept.

Businesses that sell on credit decide every day whether to send the next order. Safe Yes reads the invoices, receipts and credit notes and answers **Yes**, **Yes, but**, **No** or **Owner decides**, with the working shown. It uses fixed rules and ordinary arithmetic, not AI.

## Watch it

[![Watch the tour](screenshots/yes-but.jpg)](video/Safe-Yes-tour.mp4)

**[Full tour, 1 min 23 s](video/Safe-Yes-tour.mp4)**, recorded from the running app.
**[Short vertical cut, 54 s](video/Safe-Yes-short.mp4)**.

## In motion

**Yes, yes but, or no**

![The order check answering yes, yes but, and no](gifs/yes-yes-but-no.gif)

**Tap a score ring and the customer's card comes forward**

![A score ring turning into a 3D card with a QR code on the back](gifs/score-ring-to-card.gif)

## Alone, or inside your ERP

- **Alone:** drop in an Excel or CSV export. It finds the columns and shows what it understood before adding anything.
- **Inside an ERP:** the same rules are a separate piece your system can call before a sales order is saved, from JavaScript directly or from any language over a small web service.

```mermaid
flowchart LR
    X[Excel / CSV export] --> A[Safe Yes app]
    E[Your ERP] -- "customer, order value, records" --> M
    A --> M[Credit rules]
    M --> V{Yes · Yes, but · No · Owner decides}
    V --> E
    V --> A
```

## Screens

<table>
<tr><td width="50%"><b>What is owed, what is late, who to chase</b><br><img src="screenshots/overview.jpg"></td><td width="50%"><b>Yes, with the amount</b><br><img src="screenshots/yes.jpg"></td></tr>
<tr><td><b>Yes, but collect the old money first</b><br><img src="screenshots/yes-but.jpg"></td><td><b>No, with the reason</b><br><img src="screenshots/no.jpg"></td></tr>
<tr><td><b>A card for every customer</b><br><img src="screenshots/card.jpg"></td><td><b>QR code with their payment record</b><br><img src="screenshots/card-qr.jpg"></td></tr>
<tr><td><b>A payment record certificate</b><br><img src="screenshots/certificate.jpg"></td><td><b>Customers, scored and sorted</b><br><img src="screenshots/customers.jpg"></td></tr>
<tr><td><b>A messy export, understood</b><br><img src="screenshots/import.jpg"></td><td><b>Invoices, receipts and credit notes</b><br><img src="screenshots/invoices.jpg"></td></tr>
</table>

**[Everything it does](docs/FEATURES.md)**

## Facts

| | |
|---|---|
| What | Credit control for businesses that sell on credit |
| Built with | Plain HTML, CSS and JavaScript, no outside libraries. Node for the optional web service |
| Your data | The app keeps it in your browser and uploads nothing |
| Tested | 17 automated tests of the rules, the import, the QR code and the plug-in |
| Status | Working proof of concept |
| Not done yet | Not tried on a real company's export or connected to a real ERP. No logins or multi-user |
| Limits | The order limits are editable starting settings, not tested credit policy. The certificate is from your own books, not a credit rating |
| Pictures | The shopfront and background art are AI-generated |
| Source | Private |

---

Copyright © 2026 Khushal. All rights reserved.
