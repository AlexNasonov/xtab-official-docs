---
title: "Sort"
description: "Click Sort above the table, then Add sort, choose a field and a direction. The second and further sorts order the records with equal values of the first one."
version: "v0.10.0"
lang: "en"
order: 16
---

Click **Sort** above the table, then **Add sort**, choose a field and a direction. The second and further sorts order the records with equal values of the first one. Without a sort, records come in manual order — the order you added or arranged them in.

## Manual order of records

In a view without a sort you can rearrange records:

- **Drag a row by its number.** Point at a row — instead of its number it shows a grip of dots at the left and the icon that opens the record at the right. Press the number and drag the row: a line shows where it goes. To move several rows in a row, select cells in them first (drag over them or press Shift with the arrows) and drag the number of any of them. A plain click on the number opens the record, as before.
- **With the keyboard:** select a cell of the record and press Alt+↑ or Alt+↓ — the record goes one place up or down. The items **Move up** and **Move down** of the right-click menu do the same.
- **Undo a move** like any other edit — Ctrl+Z.

The manual order is one for the whole table: every user sees it in every view of the table without a sort, and others see a move at once. In a grouped view rows move within their group. When the view has a sort (a temporary one too), the sort sets the order: a drag and Alt+↑/↓ do not move records, and a hint above the table suggests removing the sort.

If you change a value and the record should move by the sort or disappear by the filter, it stays in place until you leave the row; a hint above the table says so. A new record stays in place the same way — even if it does not match the filter (also a temporary one, a search or the filter of an interface element) — and so do the records you pasted or filled values into, while the selection is on them. When you leave the row, the records go to their places, and the selected cell stays on the record you moved to. While a row stays in place, changes of other users that add, remove or reorder records appear when you leave the row; new values in visible cells show at once.

![A record stays in place until you leave the row](img/sorted-held.png)

If another user deletes the record whose cell you are editing, or their change takes it out of the view, the editor closes. What you typed is saved in that record, and the bar above the table says «The record is no longer in the view — the value was saved in it». If the record was deleted, the value is not saved: «The record was deleted or is not available — the value was not saved». The value never goes into a neighbouring record.

If someone changes the fields of the table while the editor of a cell, the record window or the dialog of a new record is open, what you typed is not lost: the table updates after it closes; the record window says so at its bottom, the dialog of a new record above its fields. If the field you are typing into in the record window is deleted meanwhile, «The field was deleted in another window or by another user — the value was not saved» appears under the field, and what you typed stays in it.

If you have no right to change the view, you can still set a filter and a sort: only you see them, and they reset when the page reloads. The bar above the table then shows **Temporary filter and sort** with a **Reset** button. They stay when someone changes the fields of the table meanwhile. A condition on a deleted field stays in the panel of the filter marked «Field deleted» and does not apply, and the **Filter** button shows a mark: remove or correct the condition. A sort and a grouping by a deleted field go.
