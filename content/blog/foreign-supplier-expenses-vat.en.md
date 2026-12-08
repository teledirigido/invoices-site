---
locale: en
slug: foreign-supplier-expenses-vat
title: 'Expenses from foreign suppliers: what to do with the VAT'
description: 'How to treat expenses for goods and services bought in the EU and outside it: invoices with no VAT, with VAT from another country, and the case of hotels, trains, planes and taxis.'
summaryText: 'An invoice from a foreign supplier can come with no VAT, with Spanish VAT or with taxes from another country. Each case is treated differently. We explain which is which, with examples of software, hotels and transport tickets.'
dateTime: '2026-12-08T09:00:00Z'
translationSlug: gastos-proveedores-extranjeros-iva
categorySlugs: [expenses, agencia-tributaria]
---

You pay for a subscription to a tool from Ireland, a hotel in France for a conference, a train ticket in Germany. You open the invoices and see that some carry VAT, some don't, and one has a tax you've never heard of. What do you do with each one?

The answer depends on two questions: **what you bought** and **where the seller is from**.

::card
---

title: Short answer
background: white
shadow: true
---

- A **service or goods from an EU business with no VAT**: you declare the VAT yourself, and almost always deduct it in the same quarter.
- A **service from a business outside the EU with no VAT** (for example, software from the US): same thing, you declare the VAT yourself.
- An **invoice that carries VAT or a tax from another country**: you neither declare nor deduct it in your VAT return. For your income tax (IRPF) it does count as an expense.
- A **hotel, train, bus or taxi in another country**: they carry whatever applies there. They are not an "EU service" for this purpose.

::

## What "reverse charge" means

When you buy from a supplier in Spain, they charge you VAT and pay it to the tax agency. When you buy from a foreign supplier who doesn't charge VAT, the process is reversed: **you declare it**, working out the Spanish VAT that would apply.

You don't pay that VAT to the supplier. You enter it in your VAT return (Modelo 303) as VAT you owe, and if the expense is deductible, you also enter it as VAT you can deduct. If it is all deductible, **the net effect is zero**: you neither pay nor recover anything. It just has to be declared.

This is called **reverse charge** (_inversión del sujeto pasivo_ in Spanish). The invoice usually says so with the words "Reverse charge".

The rate you declare is the Spanish rate for that operation: almost always **21%**. Books, newspapers and magazines, digital ones included, are at 4%.

## Case 1: a service from an EU business

You pay for Google Workspace, Meta Ads or a tool from an Irish company. The invoice has no VAT and usually shows the company's VAT number and the words "Reverse charge".

- You declare the VAT yourself (reverse charge).
- You deduct it in the same quarter, if the expense is deductible.
- The purchase also appears in Modelo 349, the informative return for transactions with the EU. There is more detail in [What Modelo 349 is](/blog/what-is-modelo-349).

## Case 2: goods from an EU business

You buy a laptop or office supplies from a company in Germany, and the invoice has no VAT. It is treated like the service: you declare it, you deduct it, and the purchase goes in Modelo 349.

If the German shop charges you German VAT on the invoice, this is not the case: go to case 4.

## Case 3: a service from a business outside the EU

You pay for software from a US company, such as a design or project management tool. The invoice has no VAT, because the US has no VAT.

- You declare the VAT yourself, just as with the EU, and deduct it if the expense is deductible.
- The difference is that it **does not go in Modelo 349**: that form only covers transactions with the EU.

An example with a 100€ subscription and no VAT:

- **What you pay:** 100€ to the supplier.
- **What you enter in your VAT return:** 21€ as VAT you owe (21% of 100€) and the same 21€ as VAT you can deduct.

The two amounts offset each other. You don't pay those 21€ to anyone, neither to the tax agency nor to the supplier. They are just declared.

## Case 4: the invoice carries VAT or a tax from another country

There is nothing to declare here. An invoice that already includes French VAT, German VAT or a US sales tax means the supplier has charged it in their own country.

- You don't declare it, because it has already been charged.
- You don't deduct it in your VAT return: only Spanish VAT is deducted.
- It does count as an expense in your income tax (IRPF). In other words, the full amount of the invoice is a cost of your activity.

That is why it is important to tell this case apart from the previous one. An invoice with no taxes from a US supplier is case 3. An invoice with a tax from that country included is case 4.

## Case 5: normal expense

A foreign supplier who invoices you with Spanish VAT, or an expense with no VAT that is not a purchase of services from a business abroad (a tourist tax, for example). It is treated like any other expense: you deduct the Spanish VAT it carries, if it carries any.

## Accommodation and transport: where it happens is what counts

Hotels and transport tickets are the most common exception. Even if the supplier is an EU business, **you don't have to declare VAT**, because these services are considered provided where they happen:

- A **hotel night** is provided where the hotel is.
- A **train, bus, plane or taxi ticket** is provided in the countries the passenger travels through, whether the buyer is a private person or a business.

The consequence is the same for all of them:

::card-group

::card
---

background: white
title: Hotel in France with VAT
---

- The invoice carries French VAT.
- You neither declare nor deduct it in your VAT return.
- It counts as an expense in your income tax.

::

::card
---

background: white
title: Train in Germany with no VAT
---

- The invoice has no VAT, for whatever reason.
- There is no VAT to declare.
- It is a normal expense.

::

::card
---

background: white
title: Tourist tax
---

- It is a local tax that is not VAT.
- There is no VAT to declare.
- It is a normal expense.

::

::

Tickets within Spain follow the usual rule: they carry Spanish VAT, which you deduct if the expense is linked to your activity.

Goods are different. If your business hires the **transport of goods**, reverse charge can apply there, as with any other service.

## How Nitidez handles it

When you create an expense, Nitidez asks about the **VAT treatment** and suggests an answer based on the supplier's data. The options follow the map above:

- Normal expense (Spanish VAT or no VAT).
- VAT from another country included in the invoice.
- Services or goods from an EU business.
- Expense from a business outside the EU.

If you are not sure, choose **"I'm not sure"**. The expense stays pending review and Nitidez reminds you on the dashboard until you resolve it. Once you answer, Nitidez places each amount in the form where it belongs: the 303 and, for purchases from the EU, the 349.

There is one thing you have to do yourself: choose correctly between cases 3 and 4, by checking whether the invoice carries any tax. Nitidez gives you a hint, but it can't read the intention behind each invoice for you.

If you have connected the [Nitidez MCP connector](/blog/what-can-the-nitidez-mcp-do) to your AI assistant, it can help too: it shows you the expenses pending review and how to handle them.

A physical purchase of goods arriving from outside the EU goes through customs and is another case, which Nitidez does not cover for now.

## In short

- No VAT on the invoice and a foreign supplier: you declare the VAT yourself.
- It goes in Modelo 349 only if the supplier is in the EU.
- With VAT or taxes from another country on the invoice: it is neither declared nor deducted in your VAT return, but it does count as an expense in your income tax (IRPF).
- Hotels, trains, buses, planes and taxis: they carry whatever applies where they happen. These expenses are not reverse charge, but they count as an expense in your income tax (IRPF).
