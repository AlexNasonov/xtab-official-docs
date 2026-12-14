---
title: "Formulas"
description: "A Formula field computes a value from other fields of the record, for example {Price} * {Quantity}."
version: "v0.10.0"
lang: "en"
order: 9
---

A **Formula** field computes a value from other fields of the record, for example `{Price} * {Quantity}`.

1. Add a field of type **Formula** and type the formula. Field names go in braces.
2. After `{` xtab offers the fields — all but the field of the formula itself, in the order of the columns, then the hidden ones; a field that itself reads this formula is shown dimmed: a reference to it would make a cycle. As you start typing a function name it offers the functions. Choose one with the arrow keys and press Enter.

   ![Field suggestions while typing a formula](img/formula-offers.png)

3. A mistake is underlined at once, and the text below the formula says what is wrong.

   ![A mistake in a formula](img/formula-mistake.png)

   A formula cannot make the chain of formulas that depend on it longer than 32: those formulas are named under the formula, and it cannot be saved.

4. While you type a function, the text below the formula shows its arguments and what it does.

   ![A hint on the arguments of a function](img/formula-hint.png)

5. The line **On the selected record:** shows the result on the current record.
6. Click **Create field**.

A formula recounts by itself when the fields it depends on change. In a big table the recount runs in the background, and the values update as it goes.

![The values of a formula](img/formula.png)

If a formula, a lookup or a rollup gives a number, the **Edit field** window lets you choose how to show it: **Format** — **Number**, **Currency** or **Percent**, and **Decimal places** — then every value has the same number of places (**As computed** — as many as it has). For a currency choose the currency and, if needed, clear **Show the currency sign**. A percent shows a share: `0.5` is 50 %. The summaries under the column take the same format. For a formula, the line **On the selected record:** in this window shows the value in the chosen format at once. This is only how it looks: the values, filters, sorting and export do not change.

The functions are the ones you know from Excel and Airtable: `IF`, `ROUND`, `SUM`, `CONCATENATE`, `DATEADD`, `WORKDAY`, `ARRAYJOIN`, `REGEX_MATCH` and more. Every function with an example is in the section «Formula function reference» below.

You can filter, sort, group and summarize by the result of a formula. A formula can also be the primary field, so that records are named by its value.

![A formula as the primary field](img/formula-primary.png)
