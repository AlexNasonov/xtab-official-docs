---
title: "Filter"
description: "A filter keeps only the matching records in a view. Click Filter above the table, then + Condition: choose a field, a condition (for example «contains», «greater than», «today») and a value."
version: "v0.10.0"
lang: "en"
order: 15
---

A filter keeps only the matching records in a view. Click **Filter** above the table, then **+ Condition**: choose a field, a condition (for example «contains», «greater than», «today») and a value. Several conditions are joined by «and» or «or»; **+ Condition group** puts conditions in brackets. A link field lists the conditions by records first — «has any of the records» and «has none of the records» (the records are chosen from a list), «is empty», «is not empty» — and below, in the group «By name», «name is», «name contains» and the others: they compare the names of the linked records as a text, all the names of a cell of several records joined by commas.

![A filter by name](img/filter.png)

**A field of another table through links.** Each **Link** field has an item «**Project → …**» in the list of fields: it puts the list of the fields of the table «Projects» beside it — choose a field there or, to go further, an item «… → …» again. Up to three links can be walked so: for example, «**Project → Project group**» — «name is» «North» keeps the contracts of the projects of that group. A condition with a path takes two lines: the lists of the path on top, the operator and the value under them. The focus stays in the list you chose in — move to the next list with Tab. When a field or a table of the path is deleted, its step shows as **Field deleted** or **Table deleted**: the condition is kept but does not apply until you remove it or choose another step; the button **Filter** of the closed panel — or **Color**, for a path in a rule of the colour — bears the mark «Part of the condition does not apply», without reloading the page.

![A filter through links](img/filter-path.png)

**Comparing with another field of the record.** The list of operators of a number, a date, a text, a single select and a user has the group **Compare with a field**: «> field», «before field», «= field» and others. The value is another field of the same record of the same type: for example, «**Advances** > field **Contract price**». When either of the two fields is empty, the condition does not hold.

**The current user.** The list of people of the fields «User», «Multiple users», «Created by» and «Last modified by» starts with **Current user** — the one who looks at the records: everyone sees their own. It works at the end of a path too: «**Project → Project group → Department → Staff** — Current user» keeps the contracts of the project groups of your department.

The button lights up and shows the number of conditions. To remove a condition, click the cross to its right.

A new record in a filtered view — by **+**, the row **New record**, Shift+Enter or rows pasted below the last one — takes the values of the filter at once, so it stays in the view. For example, with the filter «Color — Green» the field **Color** of the new record is **Green**. A value is set only when the filter leaves no choice: the condition «is» (or **Current user** for a user field), a checkbox, «is any of» with one option, «has all of» and «is exactly» for a multiple select and several users. A link takes a value when the filter names one record: «has any of the records» with one record chosen, or «name is» when only one record has that name. Conditions that many values meet («contains», «greater than», «is not», «is not empty», the dates «today» and periods), conditions through links and comparisons with another field, conditions inside an «or» group, conditions on dates with time and computed fields, and two conditions asking different values of one field set nothing. A temporary filter works the same way.
