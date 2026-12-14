---
title: "Working together"
description: "Changes by other people appear in your table by themselves, without reloading the page: new and deleted records, edits of cells, new fields."
version: "v0.10.0"
lang: "en"
order: 31
---

Changes by other people appear in your table by themselves, without reloading the page: new and deleted records, edits of cells, new fields. So it is after a break too — a tab hidden for long, a lost connection, a restarted server: the table and the elements of interfaces catch up by themselves, changed fields included. If another person changes the same record while your edit is being saved, their value in another field stays.

If the server did not answer the creation of a record — undoing a deletion included — or the submission of a form (except a public form — send it again yourself), xtab repeats the request by itself — for up to a minute — and the buttons of the form or the message line of the table show «No answer from the server — trying again…». The repeat makes no second record: the server knows a request it already ran.

## Access to a workspace and a base

Who works in a base is shown by **Manage base** → **Access** at the end of the row of table tabs; for a workspace — **Manage workspace** → **Access** in its heading on the start page. A reader, a commenter and an editor open the same dialog with the button **Members**: it lists the members, and roles cannot be changed there.

- The dialog lists the members with their roles: a **Reader** sees the data, a **Commenter** also comments, an **Editor** changes records, a **Creator** changes tables, fields and views, an **Owner** manages everything, access included. A reader and a commenter see the records of tables for viewing only: the grid, the kanban and the window of a record offer no editing, no **+** of a new record, no deletion and no import, and only a creator and an owner add or change a field. The buttons **+ Table** and **From a file** to the right of the tabs, **+ New grid**, **+ New kanban** and **+ New form** in the list of views on the left, as well as **Rename**, **Duplicate** and **Delete** in the row of a view are seen only by a creator and an owner.
- A role in the workspace holds in all its bases. The dialog of a base shows such members apart — “From the workspace”; a role in the base can only raise it.
- To add a person, enter their email address or name, choose a role and click **Add**. A member of the organization can be picked from the hints — the role appears at once; a new person gets an invitation by email.
- A role is changed in the list next to the person; the cross removes access. A creator gives roles up to Editor, an owner any role. The last owner cannot be removed.
- The **Leave** button on your own row removes your own access.
- A role can be given to a group too: choose **Group** in the form, then the group and the role. Every member of the group gets the role.

![Access to a base](img/access.png)

## API tokens

A token lets a program (a 1C exchange, a BI report) reach xtab as you. **Account menu → API tokens**.

- **New token**: enter what it is for, tick the permissions (sensitive ones are marked), choose all your bases or only some, the life and, if needed, the addresses it may be used from. xtab asks for your password.
- The value of the token is shown once — click **Copy** and keep it like a password. Afterwards only its last four characters are shown.
- **Revoke** switches the token off at once.
- **Service accounts** are for integrations that must not depend on an employee. The administrator creates them, they get roles in the Access dialog, and their tokens are issued by the administrator and the members of the responsible group. A blocked service account gets no new tokens — unblock it first.
![API tokens](img/tokens.png)

- The administrator of the organization sets the policy of tokens here too (who issues them, the longest life, limits) and sees every token of the organization. To relax the policy — lift a limit, allow a longer life or let more people issue tokens — xtab asks you to confirm your password or a passkey.
