---
title: "Kanban"
description: "A kanban shows records as cards in stacks, by a single select or a user field. It suits tasks, requests and deals moving through stages."
version: "v0.10.0"
lang: "en"
order: 25
---

A kanban shows records as cards in stacks, by a single select or a user field. It suits tasks, requests and deals moving through stages.

- **Create:** click **+ New kanban** in the list of views on the left, type a name and press Enter, then choose the field in the list **Field of the stacks**.
- There is a stack for every option of the field and one for **No value**; the header of a stack shows the number of its cards. All stacks are as wide: a long name of an option is cut and shows in full in the tooltip.
- A card shows the primary field and the next fields of the table; hide the ones you do not need with **Hide fields** above the kanban. Filter and sort work as in the table: without the right to change the view they are temporary — yours only, with the note **Temporary settings** and the **Reset** button above the kanban.
- **Move a card:** drag it with the mouse or a finger to another stack or another place, and the value of the field changes by itself. With the keyboard, select the card and press Alt with an arrow. If the move fails (for example, the connection is lost), the card goes back to its place and the reason shows above the kanban.
- **Open the record:** click the card or press Enter. This window holds one record: the arrows ↑ and ↓ do not go to the neighbouring cards, Esc closes it.
- **New record** at the bottom of a stack creates a record with the value of that stack and the values of the filter (see «Filter»): the stack scrolls to the new card, and “Record created” shows above the kanban. The record opens in a window with the cursor in its first field; once the window closes, the new card is chosen.

![A kanban by status](img/kanban.png)
