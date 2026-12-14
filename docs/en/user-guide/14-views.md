---
title: "Views"
description: "A view is a way of looking at a table: which fields are visible, in what order and how wide the columns are, which records are picked and how they are sorted, grouped and coloured."
version: "v0.10.0"
lang: "en"
order: 14
---

A view is a way of looking at a table: which fields are visible, in what order and how wide the columns are, which records are picked and how they are sorted, grouped and coloured. A table can have many views; they share the data. The list of views is to the left of the table; the panel button at the start of the bar above the table hides and shows it.

![A view with tall rows](img/views.png)

- **New grid:** click **+ New grid** in the list on the left, enter a name and press Enter. A new view shows every field.
- **Rename, duplicate, delete:** point at a view in the list and click the pencil, the copy icon or the bin. The last view of a table cannot be deleted.
- **The order of the views:** drag a view in the list to its new place, or go to it with Tab and press Alt+↑ or Alt+↓. The order is the same for everyone and changes for the others at once; the creator and the owner of the base may change it. A new view and a duplicate go to the end of the list.
- **Hide fields:** click **Hide fields** above the table and switch off the fields you do not need; **Hide all** and **Show all** do it at once.
- **Row height:** click the rows icon above the table and choose **Short**, **Medium** or **Tall**. In medium and tall rows a long text wraps by words onto the next lines of the cell (two lines in medium rows, four in tall ones), and each paragraph of a long text starts on a new line; what does not fit ends with an ellipsis — the whole text is in the record window. Email addresses, web addresses and phone numbers wrap as a text does; numbers, dates, choices, people, linked records and files stay on one line at the top of the cell.
- **Column width:** drag the right edge of the header of a column.

Every view remembers its own settings. Everyone who opens a view sees it the same way.

The filter, the sort, the grouping, the colours and the summaries are saved as soon as you change them; if the server asks to wait, xtab waits and saves them again by itself. If they still cannot be saved, «View settings not saved» appears above the table or the kanban with the button **Retry** — its hint tells why. Your settings are not lost: the open panels **Filter**, **Sort**, **Group** and **Color** show them and the same line with **Retry**. Click **Retry** — while the settings are being saved, «Saving…» shows in place of the message, and it goes once they are saved; the next change of the settings saves them too, together with the earlier ones. Settings not saved are forgotten when you sign out or reload the page.

A table opens in the view you chose in it last, both from its tab and after the page is reloaded. This is remembered for you in this browser and does not change the order of the views for the others. The address bar holds the address of the view shown: a link copied from it opens the same view for a colleague. If the remembered view was deleted, the first one opens.

On a narrow screen, such as a phone, the list of views is hidden at first so that the table takes the whole screen; the panel button opens it over the table, and choosing a view, the Esc key, a click outside the list or the cross button **Hide views** in it closes it again.
