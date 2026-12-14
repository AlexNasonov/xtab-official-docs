---
title: "Lookup, count and rollup"
description: "These fields take data from linked records and update themselves when the linked records change."
version: "v0.10.0"
lang: "en"
order: 8
---

These fields take data from linked records and update themselves when the linked records change.

- **Lookup** shows the values of a chosen field of the linked records, such as the cities of the suppliers. In the field form choose the **Link field** and the **Field of the linked table**. In the table every value is on its own grey pill, and in the record window, the kanban, the list and the headers of groups the values are separated by semicolons, so numbers with separators do not run together: «123,456.11; 11,235».
- **Count** counts the linked records. Choose the **Link field**.

![A lookup of supplier names](img/lookup.png)

A lookup of texts — names, choices, names of people — can be filtered, sorted and grouped by: its values compare as one text separated by commas. A lookup of numbers, dates or checkboxes cannot be chosen in a filter, a sort or a group yet — add a formula over it, such as `ARRAYJOIN({Prices}, ", ")` or `SUM({Prices})`, and filter by the formula.

Link and attachment fields cannot be looked up — they are not in the **Field of the linked table** list. To show a field of a record linked to the linked one, use two lookups. For example, the link «Group» of «Items» leads to «Item groups», and the groups have a link «Dictionary»: first add a lookup «Dictionary name» through «Dictionary» in «Item groups», then a lookup of that field through «Group» in «Items».

A lookup keeps at most 100 values — the first ones in the order of the link. If there are more, the right edge of the cell shows how many there are in all, as a link to many records does, and the record window shows the number at once, over the values; a long list of values scrolls inside its field. Formulas, rollups and lookups over such a lookup, as well as filters, sorting, search and export, see only these first 100 values. If a lookup goes back through the same link — for example, a lookup in «Items» through «Group» of a field of the group that itself looks up the names of all the items of the group — every record gets a list of all records of its group; the field form warns about it.

![The count of linked records](img/count.png)

- **Rollup** computes one value over the linked records. Choose the **Link field** and the **Field of the linked table**, then enter an **Expression**. `values` in it stands for the values of the field in the linked records:
  - `SUM(values)` — the sum;
  - `MAX(values)` — the largest value, dates included;
  - `AND(values)` — for checkboxes;
  - `ARRAYJOIN(values)` — all values separated by commas.

  **Only the linked records where** limits the rollup to the matching records; its conditions work the same way as in a filter.

![The form of a rollup](img/rollup-form.png)

![A rollup in the table](img/rollup.png)

If you delete a link field — the inverse field in the other table too, which takes it along — or the field of the linked table a lookup, a count or a rollup reads, their cells show the error `#FIELD_DELETED` at once (a count shows an empty cell) instead of the values they had. So does a rollup whose condition names a deleted field of the linked table, or a field whose type changed so that the condition no longer fits it (a checkbox that became a number, for example): xtab does not count it over every linked record. The **Edit field** window of such a lookup, count or rollup says the field was deleted and the values are no longer counted; only its name and format can be changed there — to get values again, create a new field. If the link is intact and a field of the condition was deleted or changed its type, the window warns about it and the row of the condition shows «Field deleted» or that the operation does not fit: remove the row or correct it and save — the rollup is recounted. If the field of the linked table is deleted while the window of a new lookup or rollup is open, it stays chosen, marked «Field deleted», with a note under the list; a row of the condition of a new rollup on a deleted field gets a note too. **Create field** does not act until you choose another field and remove or correct such a row.
