# Tracker settings

Here are the tracker's settings: where to find each one, what it does and where to read about it in detail. Your name, password, language, time zone and appearance are changed separately, in your [profile](profile.md#data).

The tracker keeps goals, events, columns and the other settings on this page in your account, not in the browser, so they're the same on another computer. The exceptions are [the currency, the report's time zone and the tag order](#view).

> [!NOTE]
> If a particular member is selected in a team section, the goal, event and column windows show and save that member's settings, not yours.

<a id="goals"></a>
## Goals

In the "Leads" section it's the "Goal" button above the table, and in "Statistics" and "Analytics" it's the target icon with the "Goal settings" hint.

Goals split your leads into groups, such as registrations and deposits. You can switch on up to five of them: the checkbox switches a goal on, the "Code" goes into the `goal` parameter of the [postback](postback.md#manual), and the "Name" is what the goal is called in reports.

![The "Goal settings" window: five goals with codes and names, Registration (reg) and Deposit (dep) ticked](img/goal-window.png)

Statistics by goals and the fine points of postbacks are covered on the "[Goals](goal.md)" page.

<a id="events"></a>
## Events

In the "Statistics" and "Analytics" sections, click the button with two bars and the "Event settings" hint above the table.

Events count what a visitor does on the site without creating leads: a page view, a scroll, a click. You can switch on up to five of them: the checkbox switches an event on, the "Code" goes into the `ev` parameter of the request, and the "Name" is what the event is called in reports.

![The "Event settings" window: five events with codes and names, pageview, scroll and click ticked](img/event-window.png)

How to send an event from a site and what the statistics will show is described on the "[Events](event.md#send)" page.

<a id="columns"></a>
## Table columns

The set of columns is changed with the gear button above the table: tick what you need in the "Column settings" window and save. Each of the four sections has a set of its own.

| Section | What you can add |
|---|---|
| [Leads](stats.md#leads) | Real status, IP address, goal, cost, customer, name, phone, email and comment |
| [Click log](stats.md#log) | The marks of a unique click and of a jump to the second step (landing page), the IP address, price and customer |
| [Statistics](stats.md#columns) | Everything that isn't on the screen right away, spend, goals and events included |
| [Analytics](stats.md#anal) | The same as in "Statistics", but with a separate set |

Goal and event columns only appear in the window after you've switched on the [goals](#goals) and [events](#events) themselves. To get the default set back, untick all the checkboxes and save.

An Excel report from "Statistics" or "Analytics" gets only the columns that are switched on. This choice doesn't affect the lead and click downloads.

<a id="graph"></a>
## Graph

Only "Statistics" has a graph, and it's hidden by default. Click the line "The graph is hidden, press here to show" above the table and use the checkboxes above the columns to choose what to draw. You can choose from the columns that are switched on in the table. Click "On the graph" to hide the graph again. The tracker remembers all of this.

![A report on three ways with the graph open: bars for uniques, all leads and total earnings, the column checkboxes below them and "On the graph"](img/stats-graph.png)

Sorting and downloading the report are covered in the article on [statistics](stats.md#graph).

<a id="view"></a>
## Currency, time zone and tag order

These settings change how reports look, and the tracker doesn't keep them for long.

- **Currency** - the list in the top bar of "[Statistics](stats.md#clicks)" and "Analytics". While it says "— $ —", the amounts are added up as they are. If you choose a currency, all amounts are converted to it, and the choice lasts until the end of your session.
- **Time zone** - in the advanced filters window behind the funnel button. Normally it's the one from your profile, and the one chosen here applies only to the open report.
- **Tag order in [Analytics](stats.md#anal)** - drag the tags in the row above the table into place (on a phone this row is tucked away under the "Source" button) and click "Show". The order lasts until the end of your session.

<a id="storage"></a>
## Site storage

Open the "Sites" section and click "Settings". This is where you connect your own server for landing pages, prelandings and white pages. The form holds a ready-made setup command and the storage settings, which the script fills in by itself after the installation.

- **Setup command** - run it on a clean server running Debian 13.
- **Site storage is set up and active** - without this checkbox the tracker doesn't use your server.
- **Primary domain** - your sites open on it.
- **Control URL** - the server's IP address with the protocol at the start and a slash at the end.
- **Control key** - the one the script showed you.
- **Parking IP** - the addresses to point domains at, if that isn't the storage server itself, separated by commas or spaces.

![Site storage settings: the setup command with the key masked, the checkbox "Site storage is set up and active", the primary domain, control URL, control key and parking IP](img/sites-setup.png)

At the bottom of the same page, the "Front server" block holds a command that installs a reverse proxy in front of the storage. If your team has its own storage, members have no "Settings" button: [the team lead sets up](team.md#sites) the team's storage.

The step-by-step installation and changing keys are covered in "[Site storage](sites.md#setup)", front servers and storage networks in "[Storage tricks](tricks.md#front)".

<a id="privateflare"></a>
## PrivateFlare

[PrivateFlare](https://docs.privateflare.com/) is a paid service that turns your servers into proxies in front of the storage. The tracker can add parked domains to the service and find out the nodes' addresses by itself. This is set up in the "Private Flare" block on the same storage settings page. If the block isn't there, the administrator hasn't allowed users to set the service up themselves.

- **Enable syncing of parked domains with PrivateFlare** - without this checkbox the tracker doesn't add domains to the service.
- **API-key** - the key from the service's panel. If it works, the "Balance" line appears after you save.
- **Automatically fetch parking nodes IP addresses** - the nodes' addresses show up in the "Domains" section by themselves if the "Parking IP" field is empty.
- **Caching** - "Default" is the recommended level.
- **Convert images into WEBP format, Auto-minify resources and Auto-redirect to HTTPS** - all three are on by default.

The block has a save button of its own. If PrivateFlare is set up for the team, your domains go through it.

![The "Private Flare" block: domain syncing and fetching of node addresses are on, caching is "Default", and below them WEBP conversion, minification and the HTTPS redirect are ticked](img/tricks-pf.png)

> [!WARNING]
> **Important!** If Cloudflare stands in front of PrivateFlare, switch off the conversion of images into WEBP, the minification and the redirect to HTTPS, and in Cloudflare itself choose the Flexible mode. Otherwise you'll get an endless redirect.

How to set up nodes and connect the service step by step is told in the section about [PrivateFlare](tricks.md#privateflare).

<a id="domains"></a>
## Domain notifications

The gear button in the "Domains" section opens the notification settings, shared by all your domains:

- **Status change** - by email or in Telegram.
- **Expiring domains** - a nightly list by email or in Telegram.

For Telegram, enter your bot's token and the chat ID. If you're connected to the [Telegram bot](tgbot.md) add-on module, these fields aren't there: the tracker's bot sends everything. Team domains have settings of their own, in the "Team - Domains" section.

![Notification settings: email, Telegram, bot token and chat ID](img/domain-notify.png)

> [!WARNING]
> **Important!** A domain that stays in the "Error" status for 15 days in a row is deleted automatically along with its files. Turn on status change notifications.

Where to get the chat ID and when the notifications arrive is described in the "[Domain monitoring](domain.md#monitor)" section.
