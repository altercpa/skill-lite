# Blacklists

We provide ready-made blacklists of suspicious addresses and headers. You can create your own blacklists and use them together with the system ones or instead of them. In [filter campaigns](start.md), suspicious bots and requests with incomplete headers are always blocked at the system level.

<a id="filter"></a>
## System blacklists

You have a number of system filters at your disposal for your filter campaigns and flows.

- **AlterCPA One** of the **IPv4**, **IPv6** and **Net** types - static blacklists with the addresses of proxy servers and suspicious providers. They are rebuilt several times an hour from scans of the Internet's addresses and our suppliers' blacklists.
- **AlterCPA VPN** of the **IPv4**, **IPv6** and **Net** types - blacklists with the addresses of VPN services.
- **AlterCPA Smart** of the **IPv4**, **IPv6** and **Net** types - smart blacklists that grow in real time based on incoming traffic.

The set of system lists depends on your tracker. You won't find them in the "My filters" section, and you can't open or change them: they show up in the "[Filters set](start.md#filter)" field of a campaign. Some of the supplier's lists need an access key, which the administrator enters: if such a list isn't updating, write to the administrator.

For the best protection of your site from junk traffic, we recommend using the default filters, that is, leaving the "Filters set" field alone altogether.

<a id="use"></a>
## Where the lists work

**In a filter campaign.** As long as nothing is selected in the "Filters set" field, the [campaign](start.md) uses all active default lists: the system ones, your own and the team's. Select even one list, and only the selected ones will work: the default lists won't be added to them. Need both? Tick the system lists along with your own. If you hide a list after selecting it, it keeps working in that campaign until you save the campaign settings again: a hidden list is no longer in the field, so it drops out when you save.

**In the tracker's flows and ways.** If a [flow](filter.md#manual) or a [way](split.md#wayfilters) has the blacklist filter on, only the active default lists with addresses, subnets and IPv6 work there. Header lists only work there through a filter campaign [connected to the flow](filter.md#campaign).

**Who not to block.** The campaign's "[IP white list](start.md#lists)" beats any blacklist: the addresses in it aren't filtered at all.

**When it kicks in.** New entries start working instantly. The exception is IPv4 subnets: adding or removing a subnet can take up to 11 minutes to take effect.

<a id="personal"></a>
## Personal blacklists

You can create your own blacklists in the "My filters" section (in the collapsed menu it's "My black lists" inside "Cloaker"). To create a new blacklist, think up a name for it, choose a type and click "Add" above the table. The types are:

- **IP addresses** - for individual IPv4 addresses and pinpoint blocking.
- **IP networks** - for blocking ranges of IPv4 addresses.
- **IPv6 addresses** - for blocking IPv6 subnets and addresses.
- **Headers** - for blocking stop words in request headers.

Blacklists are split by type for better performance. You can't add an IPv6 address to a regular IPv4 list, and the type of a list can't be changed later.

![My filters: the add form and four lists - subnets, addresses loaded from a link with a green update time, headers and a hidden IPv6 list](img/blacklist-lists.png)

The table shows the list's status, the "Default" mark, the type, the size (the number of entries) and the time of the last update. The "View" button opens the entries, "Settings" opens the name, the checkboxes and [loading from a link](#mirror), and "Delete" removes the list with all its entries.

> [!WARNING]
> **Important!** If all the lists selected in a campaign have been deleted, the campaign is left with no blacklists at all: the default lists won't switch on by themselves. After deleting, open the settings of that campaign and save them - either with other [filter sets](start.md#filter) selected or with the field empty, so that the default lists start working.

A new list is active right away, so all you have to do is fill it in and set it up:

- **Status: active or hidden** - decides whether the list can be used at all. Hidden lists don't appear in the filter selection field.
- **Default** - the list will be active automatically in all campaigns that have no filters selected, and lists of addresses and subnets also in flows and ways with the blacklist filter on.

You can switch either of the two by clicking "Active" or "Hidden" right in the table.

Most of the time you'll want lists with both boxes ticked - active and default. The first one is on from the start, don't forget to switch on the second.

<a id="entries"></a>
### Filling a list

Open the blacklist by its name or with the "View" button. Above the table there's a form for adding entries: fill in the fields and click "Add".

- **IP-address** - a single address or the address of the subnet you want to block. It has to be the starting address, not a range.
- **Size** - only needed for IP networks (8 to 31) and IPv6 (32 to 128). The standard size is 24 for an IPv4 subnet and 64 for an IPv6 one (going higher isn't recommended for IPv6, 64 is optimal). The field is empty at first, so don't forget to fill it in.
- **Comment** - a short note that will help you remember later why you blocked this or that address. You pick it from a [list](#csv).

![The Farm Nets list of subnets: search, the add form with the size, six subnets with ranges and comments, one of them with an expiry time, and the import row below the table](img/blacklist-entries.png)

Made a mistake? The "Settings" button in the entry's row lets you correct the address, the size and the comment, and "Delete" removes the entry.

Can't figure out why a visitor got banned? Type their address into the search above the table and click "Find": in a list of subnets or IPv6 addresses, this also finds the subnet that covers the address. You can filter the entries by comment there too.

The "Expires" column shows how long an entry has left. You can't set this in the form: the expiry time comes from a [CSV file](#csv) or through the [API](../../references/api-blacklist.md#block). Expired entries are deleted automatically.

Need to ban straight from your own script? That's what [quick blocking through the API](../../references/api-filter.md#block) is for.

<a id="rules"></a>
### Header rules

In header blacklists the fields are slightly different from those in address lists:

- **Text** - the keyword or regular expression to block by.
- **Header** - choose from the drop-down list which header we should check.
- **Comment** - there for your convenience, just like the note in an address list.
- **RegExp** - switch it on to make the rule work as a regular expression: with delimiters and modifiers, for example `/facebook/i`. Without delimiters such a rule won't work. With RegExp off, the text is searched for as a part of the header, case-insensitively.
- **WL** (white list) - the rule works the other way round: the visit is blocked if the header doesn't match the text or isn't sent at all. A visit that does match still goes through all the other checks as usual.

![The Stop Bots header list: the add form with RegExp and WL, rules as text and as regular expressions, one of them a white list rule, one with an expiry time](img/blacklist-headers.png)

Two examples for the User-Agent header:

- A black list rule with the text `HeadlessChrome` blocks everyone who has this word in their User-Agent.
- A white list rule `/iphone|android/i` with RegExp and WL switched on blocks everyone except those who have iPhone or Android in their User-Agent.

In the "Settings" of an entry these two switches are called "Match" (Text or RegExp) and "Rule" (Black list or White list). Above the table you can also filter the entries by header.

> [!WARNING]
> **Important!** White list rules all apply together: a visit that fails even one of them is blocked. To allow several variants, combine them in a single regular expression.

> [!WARNING]
> **Important!** Working with blacklists takes some technical knowledge. You need to understand what a subnet size is to block addresses. You need to understand how regular expressions work to block headers.

<a id="mirror"></a>
### Loading a list from a link

If your list is a file somewhere on the web, the tracker can fetch it by itself. Open the list's "Settings", tick "Enable automatic list updates", choose the "Update period" (3, 6 or 12 hours, 1 day, 3 days or 1 week, with 1 day preselected), enter the "File address" and save.

![List settings: automatic updates are on, the period is 1 day, the address of a CSV file](img/blacklist-mirror.png)

You need an ordinary public `http` or `https` link of up to 500 characters, on a standard port (80 or 443), with no login or password. It may contain an access key: only those who can edit the list see the link. The file format is the same [CSV](#csv) as for import, different for each type of list.

> [!WARNING]
> **Important!** The list becomes an exact copy of the file: everything that isn't in the file is deleted. Adding, editing, importing and clearing by hand are switched off, while export stays. If you turn the loading off, you can work by hand again, and the entries stay where they are.

The first load happens shortly after you save. The "Updated" column will show the time (in green), the time with the number of failures (in red) or "Manual" for lists that aren't loaded from a link. The "Settings" show how many failures there have been in a row and when the last attempt was. After failures the tracker fetches the file less often, but with a period of up to a day it still tries at least once a day.

A file with no valid lines, with more than 10% of bad lines or with too many entries won't be loaded, and the list will stay as it was. The limits are:

- no more than 5 lists loaded from a link per user, and the same number per team,
- a file of up to 8 MB,
- up to 200000 entries, or up to 500 in a header list.

<a id="team"></a>
## Teamwork

If you work in a [media buying team](team.md), you can use the team's shared blacklists, and they work just like your own. Who can edit them and when they switch on by themselves is covered in the [Teamwork](team.md#blacklist) section.

<a id="csv"></a>
## Importing and exporting blacklists

You can export and import blacklists in CSV format. Below the list's entries, choose a file and click "Import". Next to it are the "Export" and "Flush" buttons (the latter clears the list, but asks first). After an import the tracker tells you how many entries were added, updated and rejected.

An import doesn't replace the list, it adds to it: a matching entry takes its comment and expiry time from the file (no expiry time in the line means the entry never expires), and the other entries don't change. Need a full replacement? Clear the list first. The file can be up to 8 MB, but your server may allow less.

The file encoding is UTF-8, the separator is a comma, the header text goes in quotes, and no line with column names is needed. For import and loading from a link, `;` and tabs work too. Lines are skipped if the subnet size is outside 8-31 (32-128 for IPv6), if the IP address is private or reserved, or if the header text is longer than 250 characters.

Each type of blacklist has its own format. All lists use the same comment IDs:

1. Public list
2. Suspicious
3. Corporate
4. Different User-Agent
5. GEO error
6. Header error
7. Multiple errors
8. Bad request
9. Bot

<a id="ipv4"></a>
### IPv4 addresses

A line of this list contains the IP address, the comment ID and the expiry time of the entry. The expiry time goes last as a Unix timestamp. You can leave it out or put `0` for an entry that never expires.

```
12.34.56.78,2
```

<a id="ipv4net"></a>
### IPv4 subnets

A line of this list contains the IP address, the subnet size, the comment ID and, optionally, the expiry time of the entry.

```
12.34.56.0,24,3
```

<a id="ipv6"></a>
### IPv6 addresses and subnets

All IPv6 addresses are added as subnets. We recommend using a /64 subnet. The address can be written in full or in short form. A line of this list contains the IPv6 address, the subnet size, the comment ID and, optionally, the expiry time of the entry.

```
2001:abcd::1,64,5
```

<a id="headers"></a>
### Header filter

A line of this list contains the header text, the header ID, the regular expression flag (`1` or `0`), the comment ID and, optionally, the expiry time of the entry and the white list flag (`1` or `0`).

```
"facebook",1,0,6
```

The header ID can be one of the following:

- `1` - User-Agent
- `2` - Accept
- `3` - Accept-Charset
- `4` - Accept-Encoding
- `5` - Accept-Language
- `6` - Authorization
- `7` - Cache-Control
- `8` - Connection
- `9` - Content-Disposition
- `10` - Date
- `11` - Expect
- `12` - From
- `13` - Host
- `14` - If-Match
- `15` - If-Modified-Since
- `16` - If-None-Match
- `17` - If-Range
- `18` - If-Unmodified-Since
- `19` - Max-Forwards
- `20` - Pragma
- `21` - Proxy-Authorization
- `22` - Range
- `23` - Referer
- `24` - TE
- `25` - Trailer
- `26` - Transfer-Encoding
- `27` - Upgrade
- `28` - Via
- `30` - X-Forwarded-For
- `31` - X-Purpose
- `32` - X-FB-HTTP-Engine
- `33` - X-Frame-Options
- `34` - X-WAP-Profile
- `35` - X-Real-IP
- `36` - Client-IP
- `37` - CF-Connecting-IP
- `40` - Priority
- `41` - Sec-Fetch-Mode
- `42` - Sec-Fetch-Site
- `43` - Sec-Fetch-Dest
- `44` - Sec-Fetch-User
- `45` - Sec-CH-UA
- `46` - Sec-CH-UA-Mobile
- `47` - Sec-CH-UA-Platform
- `48` - DNT
- `49` - Origin
- `50` - Upgrade-Insecure-Requests
- `51` - Save-Data
- `52` - X-Forwarded-Host
- `53` - X-Forwarded-Proto
- `54` - X-Client-CF-ASN
- `100` - Remote Address
- `101` - Remote Port
- `102` - Request Method
- `103` - Request URI
- `104` - Request Query String
- `106` - Request Scheme
