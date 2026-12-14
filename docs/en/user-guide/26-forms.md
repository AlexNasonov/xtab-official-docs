---
title: "Forms"
description: "A form collects records into a table: the members of the base fill it in inside xtab, and anyone can fill it in by a public link without signing in."
version: "v0.10.0"
lang: "en"
order: 26
---

A form collects records into a table: the members of the base fill it in inside xtab, and anyone can fill it in by a public link without signing in.

- **Create:** click **+ New form** in the list of views on the left, type a name and press Enter; the builder opens.
- In the builder set the title, the description and the message after submitting. **Add question…** picks a field of the table. A question can have its own wording (without it the name of the field is shown), a hint, the mark **Required** and a condition **Show when**, so it appears only after a certain answer to an earlier question. The value of a condition is typed as the answer is: a date as `MM/DD/YYYY` or in the calendar, a number with a point, an amount and a percent without their sign (it stands in the field already), a duration as, for example, `1:30`; a rating is chosen in a list. If the value does not fit the field (too many decimal places, for example), what to correct is written under it. Dates and numbers have only **is**, **is not**, **is empty** and **is not empty**, a date with a time, a link and rich text only **is empty** and **is not empty**; another comparison of a link or of rich text saved before is marked «The comparison … does not fit this field» — choose **is empty** or **is not empty**. **Up**, **Down** and **Remove the question** change the order and the set. Click **Save the form** — «Saved» appears beside the button.
- A form asks fields that are filled in by hand: texts, numbers, selects, checkbox, dates, files, users and links. A link is chosen among the records of the linked table with the condition of choosing of the field and the answers given so far. Formulas and system fields are not asked. Rich text is typed in the editor with the formatting buttons — headings, bold, lists, links — as in the window of a record. Users and links of several values stand under their total — for example, "3 in total" — and a long list of them scrolls inside the field.

![The form builder](img/form-builder.png)

- **Open the form** fills it in yourself, **Edit the form** goes back to the builder. After submitting, a message and the button **Submit another** appear.
- If the questions of the form or the fields of the table change while the form is open — by you in another tab or by another person — the form shows the new questions at once, there is no need to reload the page. The answers to the questions left stay, the cursor stays in the same field, and **The form was changed** appears above the questions; the answer to a question taken away goes, and if files were chosen, the line asks to choose them again. If the form changes while it is being submitted, the submission goes on, and the changed form shows how it ended — the message after submitting or an error; the answers submitted are not submitted twice. If you press **Submit** again with the same answers after no answer of the server came, no second record appears.

![A form for the members of the base](img/form.png)

- **Public link** is in the builder. **Make a link**: the link is shown once, copy it right away. **Make a new link** replaces the old one, **Revoke the link** turns the form off for everyone who had it; both ask for a confirmation first. The link is managed by whoever may change the views of the base.
- By the link the form is filled in without signing in. A public form has no questions about people or links; a question about files takes up to 5 files of up to 10 MB each. Before sending, the browser spends a few seconds proving the form is not filled in by a robot. If the check could not be prepared (no connection, an overloaded server), the form says it cannot take answers yet — press «Try again»; the answers typed are kept. If the form did not open for the connection or the server, the page says so and offers «Try again»; «Form not found» means the link is wrong or revoked, or the one who made it may no longer change the records of the table. If no answer to a submission came and you press **Submit** again with the same answers while the first one did get through, the form says «Your answer has already been received» — there is no second record.

![A public form by its link](img/form-public.png)
