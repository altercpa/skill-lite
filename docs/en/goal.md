# Goals

On top of the main statuses, you can split your leads into five different goals. This is handy for offers where a single click can bring several leads. With the RevShare model, for example, you need to collect registrations and each of the payments separately.

<a id="setup"></a>
## Setting up goals

Goals are set up in the "Statistics" and "Leads" sections. Open either of them and click the goal settings button above the table: in "Leads" it's the "Goal" button, in "Statistics" it's the target icon with the "Goal settings" hint.

![The "Goal settings" window: five goals with codes and names, Registration (reg) and Deposit (dep) ticked](img/goal-window.png)

A window with the goal settings will open:

- **Active checkbox**: switches the goal on.
- **Code**: the character code to use in the `goal` parameter of the [postback](postback.md#manual).
- **Name**: what the goal is called in reports.

You can use up to five different goals at once, and still have leads without a goal. Once the goals are on, you can set up a special view of the statistics section.

A way cap in a [split test](split.md#caps) can count a single goal too: pick it in the "Goal" field of the way settings ("No" means only leads without a goal).

<a id="stats"></a>
## Statistics by goals

In the statistics section you can switch on [extra columns](stats.md#columns) for each goal: conversion, EPC, approval rate, the number of leads by status, and money. A report downloaded to Excel gets only the columns that are switched on, the goal ones included.

![Statistics by three ways: clicks and uniques, CR and total leads for Registration, then EPC, approval rate, leads on hold, approved and trashed and three sums for Deposit](img/goal-stats.png)

The statistics of each goal use the following fields:

- The share of leads that reached the goal, out of the total number of leads.
- CR: the conversion rate from unique clicks to valid leads.
- EPC: earnings divided by unique clicks.
- EPL: earnings divided by the leads in the hold and approve statuses.
- Approval rate: confirmed leads (approve and hold) as a share of valid leads.
- Approval rate including trash: confirmed leads (approve and hold) as a share of all leads.
- The total number of leads received.
- Valid leads: the number of leads received, not counting trash.
- The number of leads by status: new, hold, approve, cancel and trash.
- Money: the total for leads in the hold and approve statuses, and a separate sum for each of the two.

> [!TIP]
> **Example**: if you work with gambling and betting, a special set of columns may come in handy. Untick all the conversion, lead and money columns that aren't tied to goals. Create two goals, registration and deposit. For the "Registration" goal, switch on conversion and the total number of leads. For the "Deposit" goal, switch on EPC, approval rate, the number of leads in the "Hold", "Approve" and "Trash" statuses, and the money columns.

<a id="postback"></a>
## Goals and postbacks

When you use goals, keep in mind that a different goal doesn't create a new lead for the same click. To create new leads, add a unique `uid` parameter to the [postback](postback.md#manual).

> [!WARNING]
> A postback with an unknown code or an empty `goal` creates a lead without a goal, and takes the goal off an existing lead.

> [!TIP]
> **Example 1**: with registrations and payments, you need separate leads for the registration and for the deposit. Use `uid=reg` for the registration, and `uid=dep` or the ID of the particular payment for the deposit.

With SOI goals, don't forget to add `status=approve` to the postback, otherwise the leads will be created in the "New" status and their money won't be added up.

> [!TIP]
> **Example 2**: if you track paid and returned orders, you don't need a new lead at the moment the order is paid for. Just use `uid` with the order ID on the affiliate network's side, and the lead will simply change its goal to "Paid order".
