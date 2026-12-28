# Google conversions

The tracker keeps a file with your conversions, and Google Ads downloads it on a schedule by itself. Leads land in the ad account together with their goal and price, and getting them there takes no code on your sites and no spreadsheets uploaded by hand.

This is an add-on module: if there's no "Google conversions" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="prepare"></a>
## What to prepare

**The `gclid` click ID.** This is how Google knows which ad click brought the conversion. Google Ads auto-tagging adds it to the ad link, and the tracker saves it to the Ad ID tag by itself, so there's nothing to set up. If your `gclid` arrives in another [tag](tags.md#tags) (UTM, SubID, Data-1 or Data-2), just choose that tag in the export settings. Some clicks from iPhone and iPad bring `gbraid` or `wbraid` instead of a `gclid`. The tracker saves them to the same Ad ID tag, and they go into the file's `Google Click ID` column, although Google expects a `gclid` there, so it may not accept those conversions.

**A domain for the file link.** The tracker's system domain will do, but it's safer to [park](domain.md#parking) a separate one, such as a subdomain of your traffic domain. The rule is the same as when running traffic: one domain per ad account. Wait for the "OK + SSL" [status](domain.md#statuses), because the file link always starts with `https://`.

<a id="add"></a>
## A new export

An export is a file with its own link and its own selection of leads. The tracker calls it a list. Open the "Google conversions" section, click the green "Add" button above the table, come up with a name and fill in the rest:

- **Tag** - where the `gclid` is stored. Usually it's `adid` (Ad ID).
- **Domain** - which domain the file link will be on.
- **Lead selection** - by flows, countries, UTM tags and the domain the lead came from. An empty field doesn't limit anything, and a tag value has to match in full. Any click ID from the chosen tag goes into the file, not just Google's, so if your traffic is mixed, limit the export by flows or UTM tags.
- **Trash and cancelled leads** - the "Exclude trash leads from the document" and "Exclude cancelled leads from the document" checkboxes remove them.
- **File mode** - while you're still setting things up, choose "Setup mode".
- **Login** and **Password** - optional, but the file is protected only when both are filled in. Stick to letters and digits: a password with quotes won't work. A protected file won't open in a browser, you'll get a 401 error instead, so [check the file](#test) without a password first.

![The "New list" window: the name, the adid tag and the domain squad-go.example, the Yoga CZ flow, empty country and UTM fields, trash leads excluded, setup mode chosen, a login and a password filled in](img/gclid-add.png)

All matching leads go into the file, not only the approved ones. The status is checked at the moment of the download, and in production mode each lead goes out once. If it's cancelled later, or its goal or price changes, Google will never find out.

Need a similar export for another account? Click the clone button in the row of an existing one: the settings will carry over to the new one.

![Google conversions: the search form and two lists with the links to their files, the production one with the date of its last download. Every row has clone, edit, reset and delete buttons](img/gclid-list.png)

The section has no team version.

<a id="test"></a>
## Testing before launch

An export has two modes:

- **Setup mode** - the file holds the newest matching leads, however old they are. Download it as many times as you like, nothing gets lost.
- **Production mode** - the file holds only new leads no older than 90 days, that is, the ones that came in after the newest lead already handed out.

Here's the order:

1. Save the export in setup mode, copy the link from the list and open it in your browser.
2. Check the downloaded file. It has one line per lead: `gclid`, conversion name, time, price and currency.
3. Everything in place? [Connect the file in Google Ads](#google).
4. Only after that, switch the export to production mode and save it. The first production download gives out everything that matches from the last 90 days, the following ones only what's new.

![The downloaded export file opened: the header line and seven conversions, each with gclid, conversion name (mreg, dep or leads), time, price and currency](img/gclid-file.png)

> [!WARNING]
> **Important!** Production mode is on by default, and in it any download uses the leads up. Open the link in your browser just to take a look, and Google will never get those conversions. Only look at the file in setup mode.

<a id="google"></a>
## Connecting it in Google Ads

In the ad account you need to create a conversion action, connect the export link to it and set a schedule, and from then on Google picks up the file by itself. The button names come from Google's help. The interface keeps changing, so yours may differ a little.

**What you'll need:**

- **Administrator access** to the Google Ads account.
- **An export in setup mode** with at least one conversion in its file.
- **The conversion names** from the second column of the file. A name is the lead's [goal code](goal.md), or `leads` for leads without a goal. Each name needs its own conversion action. Create the conversion actions before you launch the ads: Google may not count the clicks made earlier.
- **The login and password** of the export: Google asks for a username and a password when it connects a file over HTTPS. Set them after you have [looked at the file](#test). If Google can't fetch the file with them, clear both fields in the export and type anything in Google: without a password the tracker hands out the file unchecked. The link gives away neither your account nor your keys, but if the file has no password, anyone who knows the link can download it.
- **Open access to the domain.** Google downloads the file from its own IP addresses. If there's a firewall or bot protection in front of the domain, in CloudFlare for example, let those addresses through: the list is in [Google's help](https://support.google.com/google-ads-data-manager/answer/14605515).

> [!WARNING]
> **Important!** In production mode the link gives out each lead only once, so two connections need two different links. If the file has several names, make a [copy of the export](#add) for each conversion action and connect each one through its own link. With one link for all of them, the very first download takes the leads, and the other connections never get them. And while you're connecting the file or changing a connection, keep the export in setup mode.

**Step 1. Turn on auto-tagging.** Without it the ad link won't carry a `gclid`.

1. Open "Admin" - "Account settings" - "Auto-tagging".
2. Tick "Tag the URL that people click through from my ad" and click "Save".

**Step 2. Create a conversion action and connect the file.** If you have several names, repeat this step and the ones after it for each of them.

1. Open "Goals" - "Conversions" - "Summary" and click "+ Create conversion action".
2. Choose "Import" - "CRMs, files, or other data sources" - "Track conversions from clicks". In the newer interface choose "Conversions offline" and "Add data source" instead: what follows is the same, but the order may differ.
3. Under "Data source", select "Connect a new data source", then "HTTPS". Accept the customer data policy and click "Continue".
4. Select the conversion category that fits best and click "Set up". If Google asks for the conversion name right away, type it exactly as in the file.
5. Paste the whole link from the list of exports, enter the username and password, and click "Next".
6. If the file has several names, add a filter that keeps only this action's lines: the `Conversion Name` column equals the name you need, `dep` for example.
7. Match Google's fields to the columns of the file:
    - "GCLID" - `Google Click ID`.
    - "Conversion date and time" - `Conversion Time`, each line already carries its time zone.
    - "Conversion value" - `Conversion Value`.
    - "Conversion action" - `Conversion Name`.
    - A currency field, if Google offers one - `Conversion Currency`.
8. Click "Next", name the connection, click "Finish", then "Save and continue".

**Step 3. Check the conversion action settings.** Open "Goals" - "Conversions" - "Summary", click the action, then "Edit settings". Check these and save:

- **"Conversion name"** - exactly as in the second column of the file, `dep` for example.
- **"Value"** - "Use different values for each conversion".
- **"Count"** - "One" if you need one conversion per click, "Every" if you need them all.
- **"Click-through conversion window"** - 30 days by default. If your leads appear more than a month after the click, raise it to 90.
- **Primary or secondary action** - Google bids on a primary one and only observes a secondary one.

**Step 4. Set the schedule and turn on production mode.**

1. Open "Tools" - "Data manager", click the connection and choose "Edit schedule". Set the frequency to "Daily", pick the start time and the time zone, and save.
2. Switch the export to production mode.
3. Wait for the scheduled run or start the connection manually. Allow 4-6 hours after creating the conversion action: conversions uploaded earlier may take two days to show up in reports.

**Step 5. Check the result.** In "Data manager" open the connection and click "View connection runs": it shows the previous runs and their errors. A connection with a problem is marked "Needs attention" or "Urgent". Imported conversions show up in the statistics in about 3 hours, and full processing takes up to 48 hours. After the first import, compare the amounts with the tracker.

**The old way: scheduled uploads.** Google calls it legacy, but you can use it if your account has "Goals" - "Conversions" - "Uploads" with a "Schedules" tab. Here a single export is enough for all the names: Google sorts the lines into the actions itself, as long as the names match exactly.

1. Turn on auto-tagging and create the conversion actions as described above. Skip the data source step if Google lets you.
2. On the "Schedules" tab click the plus button and choose "HTTPS" in "Source".
3. Enter the link, the username and password, set the "Frequency" and the "Time", and click "Save & preview".
4. Switch the export to production mode.

<a id="reset"></a>
## Uploading again

Google failed to pick up the conversions, but the tracker already counts them as handed over? Or you opened the production link in your browser yourself? Click the yellow "Reset" button in the export's row and confirm. The next download in production mode will again give out everything that matches from the last 90 days.

Along with the lost conversions, the ones Google has already imported come back into the file too. Google won't count them twice: it skips a conversion with the same `gclid`, name and time.

<a id="trouble"></a>
## If conversions do not show up

First look at the "Downloaded" column in the list of exports: it shows the time of the last download in production mode.

- **There's no date, or it's old** - Google isn't picking up the file. Check the schedule and the link in Google Ads, the login and password, and the domain status. And make sure the export wasn't left in setup mode: the date doesn't change in it.
- **The date is fresh, but there are no conversions** - switch the export to setup mode, open the file and compare its second column with the names of the conversion actions in Google Ads. After checking, switch back to production mode.
- **The file has only the header line** - switch the export to setup mode and open the link again. Don't forget to go back to production mode after checking.
    - Still no lines - not a single lead passed the selection. Check that the ad link carries a `gclid`, that you chose the right tag, that the flows, countries and UTM tags aren't too narrow, and that the checkboxes haven't removed the leads.
    - Lines showed up - these leads are no newer than the ones already handed over, or they're older than 90 days. The former can be [uploaded again](#reset).

[Google conversion exports through the API](../../references/api-gclid.md)
