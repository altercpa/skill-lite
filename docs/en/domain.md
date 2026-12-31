# Domain parking

We don't recommend running traffic on the system domain. Everyone shares it, and it may end up on the blacklists of ad networks, so park domains of your own. You can have as many as you like, and a single flow can work on all of them at once.

<a id="parking"></a>
## Basic principles

Here's how to park a domain and use it in your flows:

1. **Add the domain to the tracker**. Open the "Domains" section, type the domain into the field above the table and click "Add new domain". You don't need www or https://, but if you paste a whole link, the tracker will pick the domain out of it. Cyrillic domains work too.
2. **Set the domain's DNS servers**. You do this in your account at the domain registrar. Choose the registrar's free DNS servers there. If it doesn't offer any, we recommend [Cloudflare](#cloudflare).
3. **Set up the domain's DNS zone**. This is also done at the registrar or in Cloudflare. What you need is the record editor, so don't confuse it with the choice of DNS servers.
    - Delete all A, AAAA and CNAME records that belong to your domain. For a root domain they are named @ or repeat the domain name, for a subdomain they carry the subdomain's name.
    - Add an A record with the same name and a [parking](#ip) IP address. The button with the server icon in the "Domains" section shows the record ready to copy.
    - If you need IPv6 and there is such an address in the list, add an AAAA record as well.
    - To have the domain open with www too, delete the old records named www and create the same ones for it as for the domain itself. The only exception is PrivateFlare: www doesn't work there.
4. **Wait for the domain to connect**. Depending on various conditions, including the phase of the moon and the intensity of the torsion fields, this takes anywhere from a few minutes to three days. To see whether the domain is ready, use the "Check" button in its row, the one with two arrows.

You can start sending traffic once the "Status" column says "Working", but it's better to wait for "OK + SSL". There's no need to issue a certificate yourself, the domain gets one automatically.

![Parked domains: the parking IPs and six domains in different statuses](img/domain-main.png)

Got a lot of domains? Click the button with the plus sign and paste them as a list, one per line. You can bind them all to a flow right there.

> [!NOTE]
> Domain won't add? Most likely it's already parked on this tracker, possibly by another user. You also can't park IP addresses or the tracker's own system domain.

<a id="statuses"></a>
## What does the domain status mean?

| Status | What's happening | What to do |
|---|---|---|
| Waiting | The domain has just been added and the tracker hasn't checked it yet | Wait ten minutes or so, or click "Check" |
| Working | The domain is parked and responds over HTTP, but there's no HTTPS yet | Wait for the certificate |
| OK + SSL | Everything is ready, HTTPS works, and there's a padlock next to the domain | Send traffic |
| Error | The tracker couldn't reach itself through this domain | Check the DNS, see the tips below |
| Wrong! | The domain responded from a different server than last time | If you've changed the server, just check again |

**Error** right after adding a domain is perfectly normal: the DNS hasn't updated yet. If it's still there the next day, go through the list: whether the domain has expired, whether it has the right DNS servers, whether the IP in the A record is correct, and whether any old A, AAAA or CNAME records are still sitting next to it.

**Wrong!** shows up once after a move to another server and disappears at the next check. If this status keeps coming back, the domain is responding from several servers in turn. Look for an extra A record in the DNS.

**Working, but still no padlock.** The site storage and front servers look for new domains every 15 minutes and request certificates for them on their own. The tracker will notice the certificate at its next check, and that may be half a day away. To avoid the wait, click "Check" yourself. There's no point in clicking more than once every 10 minutes: the data doesn't update that fast.

<a id="ip"></a>
## Where to park?

The addresses are right above the domain table, in the "Your parking IPs" line. The button with the server icon shows them as ready-made DNS records. If there are several, it picks one IPv4 and one IPv6, but any address on the list will do.

![DNS records for parking: A and AAAA](img/domain-dns.png)

You can park domains on the tracker's central server, in a site storage, on a front server or on a PrivateFlare node:

1. **Central server.** Always available, nothing to install. Just put its IP in the A record.
2. **Site storage.** This is your personal or team server, which you need to [get and set up](sites.md). A storage of your own lowers the chances of a ban from ad services and means fewer problems with blocking overall. If the "Control URL" field contains a domain, enter the server's address in the "Parking IP" field, otherwise the "Domains" section will show the tracker's addresses.
3. **Front server.** It stands in front of the storage and takes the complaints on itself. You can deploy one by following the instructions in the storage settings, and there's no limit on how many you have. For a front server's address to appear in the list, add it to the "Parking IP" field. If the storage's IP changes, the front server has to be installed again.
4. **PrivateFlare.** If the service is connected and automatic fetching of node IP addresses is on in its settings, the addresses will appear in the list by themselves. The tracker will also add your domains to PrivateFlare for you.

If your team has its own storage or PrivateFlare, you'll see the team's addresses instead of your personal ones.

You can mix the options: keep one domain on the storage and another on a front server. To move a domain, just change the IP in the A record, and in the AAAA and www records too if you have them. When the DNS updates, the tracker will show "Wrong!" once, and then the domain will be back in action and get a certificate on the new server.

> [!NOTE]
> Note for administrators: it's worth preparing a list of IP addresses for users to park their domains on. It's set in the tracker's general settings or in the settings of a personal or team site storage. Separate the addresses with a space or a comma. Both IPv4 and IPv6 will do.

<a id="glue"></a>
## Binding a domain to a flow

Normally the main page of a parked domain shows a random error, and every flow opens at its own character path. But you can bind one of your flows directly to the domain's main page. The link becomes short and pretty.

There are two ways to do it:

1. **In the flow settings.** Choose the domain in the "Domain" field and click "Glue domain". There's no need to save the flow separately, and its link will start leading to the domain's main page.
2. **In the "Domains" section.** Click "Glue it" in the domain's row, choose a flow and confirm with the button of the same name. To bind several domains at once, tick them and click "Glue it" below the table.

![Flow settings: the domain is glued and the flow link is its main page](img/domain-glue.png)

With the second option, the flow opens on the domain's main page, but the link in its settings stays the same. To change the link as well, choose this domain in the flow itself.

You can bind the same flow to any number of domains, but a domain's main page only has room for one flow. Changing the domain in the flow settings doesn't unbind the old one.

To unbind a domain, click the button with the flow in its row, choose the dash instead of a flow and click "Glue it" again. For several domains, there's the "Unglue" button below the table.

<a id="files"></a>
## Domain verification files

Sometimes a third-party service wants to make sure the domain is really yours. It gives you a small file and asks you to put it in the root of the site. Google Search Console, Yandex Webmaster and Meta all do this. You don't need server access for it: every parked domain has its own place for such files.

Here's how it works with Google Search Console as an example:

1. Park the domain and wait for the "OK + SSL" status.
2. In Search Console, add a URL prefix property, for example `https://pretty-domain.com/`, choose verification by HTML file and download that file.
3. In the "Domains" section, find the domain's row and click the light blue "Files" button with the sitemap icon.
4. Choose the downloaded file and click "Upload". Don't rename or edit it.
5. Open `https://pretty-domain.com/file-name.html` in your browser. If you see the contents of the file, go back to Search Console and verify the domain.

If the service gave you just a name and some text instead of a file, click "Create", fill in both fields and save. You can also upload several files at once.

![A domain's files: the list, upload and create](img/domain-files.png)

> [!TIP]
> **Pro tip!** Don't delete the file after verification. Google and Yandex check from time to time that it's still there, and without it they may revoke your access.

The file is available immediately and to everyone. Filters don't touch it, visits to it don't count as clicks, and you don't even need a flow. That makes this a handy place for `ads.txt` or a short privacy policy page too. Secrets, on the other hand, don't belong here.

What to know about the files:

| What | How it works |
|---|---|
| Types | `txt`, `html`, `htm`, `js`, `json`, `css`, `xml`, `csv`. Images, PDFs and files without an extension won't work |
| Name | Up to 100 characters: Latin letters, digits, dots, hyphens and underscores. The tracker removes everything else, so `my file.txt` becomes `myfile.txt`. The address is case-sensitive |
| Size | Up to 3500 bytes: that's as many Latin characters or half as many Cyrillic letters. Anything that doesn't fit is cut off |
| Address | The domain root only. You can't create a folder, and that includes `/.well-known/` |
| Replacement | A file with the same name replaces the previous one. A renamed file may still open at its old address for up to an hour |

An `index.html` file won't replace the main page: that's where the [bound flow](#glue) lives.

If a file doesn't suit you, see what else the service offers. A DNS record is added in the same place where you set up the domain for parking. A meta tag has to go into the code of the page shown by the flow bound to the domain.

<a id="manage"></a>
## Managing domains

The table shows how each domain is doing. "IP" is the server that responded to the last check. "Created" and "Expires" show the registration period, and the number next to them is how many days are left. Less than a month and it's red, less than two and it's yellow. The icon next to the creation date tells you whether the registration is in order. This information is updated once a week, and only for working domains.

The button with the chart opens the domain's statistics. To check, bind, unbind or delete several domains at once, tick them and use the buttons below the table.

> [!WARNING]
> **Important!** Deleting a domain also deletes its files, and the flows that used it go back to the system domain. If those links are getting traffic, first choose another domain in the flows and replace the links in your ads.

<a id="monitor"></a>
## Domain monitoring

The tracker keeps an eye on your domains by itself: a new one is checked within ten minutes, the rest about twice a day. You can hear about problems by email, at the address linked to your account, or in Telegram. Notifications are turned on with the gear button:

- **Status change.** A message arrives as soon as an automatic check notices a change. "Error" is the status to worry about, [the others](#statuses) usually don't call for urgent action. If you clicked "Check" yourself, there will be no notification: the result is already in front of you.
- **Expiring domains.** Every midnight the tracker sends a list of domains that expire within a month or expired no more than a month ago. Some domain zones don't disclose the registration period, so keep track of those domains yourself.

![Notification settings: email, Telegram, bot token and chat ID](img/domain-notify.png)

> [!WARNING]
> **Important!** A domain that stays in the "Error" status for 15 days in a row is deleted automatically along with its files. There will be no separate warning, so turn on status change notifications and don't put off the repairs.

For Telegram notifications you need any bot of yours and a chat ID:

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token into the notification settings.
2. Open your bot and press Start, otherwise it won't be able to message you. If you want the notifications in a group, add the bot to it.
3. Enter the chat ID. Telegram Desktop can show it: turn on Show Peer IDs in Profile in the experimental settings, and an id line will appear in the profile. Click the number to copy it without separators. Put a minus sign before a group ID and `-100` before a supergroup ID. Separate multiple chats with commas.

If the [Telegram bot](tgbot.md) module is installed on the tracker and you're connected to it, the settings won't have the token and chat fields. Just tick the notifications you want: whatever goes to Telegram is sent by the tracker's bot. The bot's ["Mail"](tgbot.md#mail) setting applies to them too. When the email notification is ticked:

- "By e-mail" - you get the email, plus a bot message only if the Telegram notification is ticked as well.
- "Both ways" - you get the email and one Telegram message.
- "In Telegram" - the bot's message replaces the email.

With only the Telegram notification ticked, you get the bot's message and no email.

When the [team's bot](tgbot.md#team) is connected, its chats get the message about a team domain if Telegram is ticked, and the email, if ticked, goes to one of the team leads, under their own "Mail" setting.

<a id="team"></a>
## Team domains

Shared domains are parked by team leads in "Team - Domains", where everything works the same way. Members choose them in the settings of their own flows, but only a team lead can bind a team domain to its main page, and that is done in this section too.

[More about team domains](team.md#domains)

<a id="cloudflare"></a>
## Parking with Cloudflare

Cloudflare provides ideal DNS servers for your domains. There are two ways to work with it, but the preparation is the same for both:

1. **Sign up for Cloudflare**. You can do it [here](https://dash.cloudflare.com/sign-up).
2. **Add your domain**. Open Domains, click Onboard a domain, enter the domain, click Continue and choose the free plan. You won't need a paid subscription.
3. **Set the Cloudflare DNS servers**. The service will show you their addresses, and you need to enter them in your account at the registrar. If DNSSEC is on there, turn it off first.
4. **Set up the DNS zone**. Open DNS Records, delete the unnecessary records and use the Add record button to add your A record as described in the [basic principles](#parking). For www you need another one just like it.

From here on, everything depends on the Proxy status field of these records. It should be the same for the domain and www.

<a id="cfdns"></a>
### Cloudflare as a DNS server

The simplest option: Cloudflare only handles the DNS, and visitors go straight to your server. Switch Proxy status to DNS only for both the domain and www, and the cloud will turn gray. Don't skip this step: proxying is usually on from the start when you add a domain. No other settings are needed.

<a id="cfproxy"></a>
### Cloudflare as a full proxy

With this option, all traffic goes through Cloudflare. It's important that the service doesn't cache anything or stop visitors with its own checks.

1. **Turn on proxying**. The Proxy status of the domain and www records should be Proxied, that's the orange cloud.
2. **Set up encryption**. In SSL/TLS - Overview click Configure, choose Flexible in the Encryption mode section and click Save. To send all visitors to HTTPS, turn on Always Use HTTPS and Automatic HTTPS Rewrites in SSL/TLS - Edge Certificates.
3. **Loosen the protection**. In Security - Settings turn off Browser integrity check. Don't turn on Under Attack Mode, or visitors will see a Cloudflare check instead of your site.
4. **Turn off caching**. Open Caching - Cache Rules, click Create rule and enter any name in the Rule name field. Below, choose All incoming requests, then Bypass cache in the Cache eligibility section, and click Deploy.

If you once set up a cache bypass through Page Rules, there's nothing to redo: the old rules keep working.
