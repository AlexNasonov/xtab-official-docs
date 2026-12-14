---
title: "Values of different field types"
description: ""
version: "v0.10.0"
lang: "en"
order: 6
---

- **Currency, percent, duration:** type the way you are used to: `1,234.50`, `12.5`, `1:30`. xtab adds the currency sign, the percent sign and the hours and minutes. If the currency sign is not needed in a table, clear **Show the currency sign** next to the currency in the **Edit field** window — the amount keeps its decimal places and thousands separators, in the grid, summaries, the record window, forms, kanban and interfaces. This is only how it looks: the value, filters, sorting and export do not change.
- **Numbers in the record window and forms** look as in a cell being edited: `2,447,051.50`, with the currency or percent sign beside the field.
- **Rating:** click the star you want — in a cell, the record window and a form. Click the same star again or **Clear** to remove the rating; with the keyboard, the arrows choose the stars.
- **Single select:** in a cell, the record window and forms, a list with a search, like **Multiple select**: select the cell and start typing the name of an option (or press Enter): the first matching option is highlighted, and Enter chooses it at once — the value is saved: in a cell the cursor stays on it, in the record window and a form — in the field. Choose another option with the arrows and Enter or a click; the options show in their colours.
- **Email and URL:** the address becomes a link.

![Currency, percent, duration, rating and URL](img/field-types.png)

- **Date and time, created time and last modified time:** to see the date alone, clear **Show the time** in the **Edit field** window — the same for a formula, a lookup and a rollup that give a date with time. The date is shown in your time zone. This is only how it looks: the time is still kept and can be entered, and filters, sorting, grouping and export work with the whole value. In the record window a date and time field shows its time too, so that it can be corrected.
- **Multiple select:** select the cell and press Enter or start typing the name of an option — the search keeps the matching ones, the first of them highlighted. Enter ticks the highlighted option, the search is cleared and the list stays open for the next one; Enter with an empty search saves the cell and moves down. Tick the options: they appear in the cell in the order you ticked them.
- **User:** press Enter or just start typing a member's name on the selected cell, and pick them from the list: the first one found is highlighted, and Enter picks them. The field setting **Several people in a cell** allows more than one person — then the right edge of the cell shows how many people it holds, and in the window of a record the number — for example, “12 in total” — stands over the pills of the members, and a long list of pills scrolls inside the field (Tab reaches it, ↑ and ↓ scroll it). A member who has not given a name in the profile is shown as “No name”.

![Multiple select and user](img/multiple-select.png)
