---
title: "Records in a table"
description: "A table shows records as rows and fields as columns. The first column is the primary field of a record: it stays in place when the table scrolls to the right."
version: "v0.10.0"
lang: "en"
order: 4
---

A table shows records as rows and fields as columns. The first column is the primary field of a record: it stays in place when the table scrolls to the right. The number of records in the view is shown at the bottom.

![A table with records](img/grid.png)

- **Select a cell:** click it. Move between cells with the arrows, Tab, Page Up and Page Down, Home and End.
- **Change a value:** press Enter or double-click the cell, or just start typing. Enter or Tab save the value, Esc cancels the edit. Numbers can be typed with commas: `1,250,000.50`. In a **Single select**, **Multiple select**, **User** or **Link** cell the letters you type go into the search of its list. A second click on the selected cell opens its list (**Single select**, **Multiple select**, **User**, **Link**), its date field or its attachments, with the cursor in the search of the list; in a text or a number a second click opens nothing.
- **Enter a date:** type it as you write it — the same in a cell, in the record window, in a form and in a filter: the month, the day and the year apart by a slash, a dot, a hyphen or a space (`5/1/25`, `05/01/2025`, `05-01-25`) or in digits in a row (`050125`, `05012025`). A two-digit year is in the 2000s: `25` is 2025. The order is month, day, year, as in the English language of xtab, whatever the language of the browser. After Enter, Tab or leaving the field the date shows as `05/01/2025`. Type a date and time with a space between them: `05/01/2025 02:30 PM` (or `05/01/2025 14:30`); the field shows the time as the table does, with AM or PM. The calendar button on the right of the field (or Alt+↓) opens the calendar of the browser; the day you pick goes into the field and is saved the same way — by Enter, Tab or leaving the field. If what you typed is not a date, xtab says so (in the record window and in a form — under the field), and the value is not saved.
- **Checkbox:** click the checkbox itself, or double-click the cell, or press Enter, or click the selected cell again. A click or a double click changes the checkbox once; a click beside the checkbox of a cell not selected only selects it.
- **Clear a cell:** press Delete.
- **New record:** click the round button **+** in the lower left corner of the table (its hint is «New record») — it shows at any scroll and at the end of the scroll covers no record — or the row **New record** under the last record. In a grouped table the button adds the record to the group of the selected cell, or to the last group when no cell is selected.
- **New record below the selected one:** press Shift+Enter. The items **Insert record above** and **Insert record below** of the right-click menu add a record above or below the selected one too.
- **Delete a record:** select any of its cells, click the bin above the table and confirm.

Fields the system fills (created time, created by, autonumber) cannot be changed.
