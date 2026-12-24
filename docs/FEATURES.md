# What Safe Yes does

All examples in this repository use invented data.

## The order check
- Pick a customer and type the order value.
- Answers **Yes**, **Yes, but**, **No** or **Owner decides**, with the amount to give on credit, the advance to ask for and the old dues to collect first.
- Shows the working, step by step.
- Says how much new selling it would take to earn back that money if it were never paid.
- Keeps a log of what the owner actually decided, and why.

## What the rules look at
- How late the customer usually pays, weighted by bill size.
- What they already owe, and how much of it is overdue.
- How much they pay in a typical month.
- With too little history, it does not guess: the owner decides.

## The second opinion
- Estimates the chance that part of an order is still unpaid 30 days after it falls due, with the main reasons.
- Learns from the business's own past bills (logistic regression) and is tested on newer bills it never saw.
- Never changes the Yes or No from the rules.
- A report card: balance match against the books, AUC and KS, what each way of deciding would have cost, and what moves the estimate.
- Shows no number without enough history, and says when an order is bigger than anything it has seen.

## Seeing the whole book
- Money to collect, overdue, days to get paid, collection strength.
- Ageing, billed against collected, money expected in, who is slipping.
- Customers with a score and grade, and a page each with reminder text and payment promises.

## Records
- Invoices, receipts and credit notes, party by party: add, edit, delete, download.
- Import from Excel or CSV exports, including untidy ones. Rows it cannot read are counted, not guessed.

## Card and certificate
- A score ring that opens into a 3D customer card.
- A QR code that opens a phone page for that customer. The record inside is encrypted and needs a passcode.
- A printable certificate of payment record.

## Inside an ERP
- Works with the ERP's own field names.
- Use it from JavaScript, or call it as a small web service from any language.
- Rows it cannot read are listed with the reason.
