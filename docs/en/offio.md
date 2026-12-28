# Offio offers

The partner platform's offers open right in the tracker. Here you can look at the rates and landing pages and connect an offer to a flow without copying links or moving sites by hand.

This is an add-on module: if there's no "Offers" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="access"></a>
## How do I get access?

Most likely you won't have to do anything. The platform has accounts of its own, and on some trackers one such account serves everybody: the section simply works. On the others your tracker user has to be linked to an account of their own on the platform.

Usually the tracker links the two by itself, in about ten minutes: it finds an account with your email on the platform or creates a new one, and sets up the return of lead statuses. Keep in mind that if the account it found already had a global postback of yours, the tracker's address takes its place. Where the automation isn't switched on, the administrator gives you access.

Until the link is there, you'll see the message "Access to the offers section is not activated" instead of offers. If it mentions ten minutes, wait, and if that doesn't help, write to your administrator. If it says nothing about waiting, write to them right away.

Above the catalog you may see your name on the platform, a "sign in" link to your account there, and the amounts on your balance and on hold. Which of these to show is up to the administrator. Why a team needs the tracker linked to the platform is explained on the page about [teamwork](team.md#right).

<a id="find"></a>
## Finding an offer

Open the "Offers" section. Choose a country, category or section, or type in the name or number of an offer, and click "Show". Quicker still, click a flag, a category or a section right in the table. If an offer has several countries, you'll see how many instead of a flag.

The icon at the start of a row tells you about access. A green check mark means the offer is yours. A crossed-out eye means you can look, but for access you need to ask the administrator.

![Offer catalog: search and filters, the All flows button, access icons, countries, CR, EPC and approval rate](img/offio-list.png)

When choosing an offer, look at three figures:

- **CR** - the conversion rate from clicks to leads.
- **EPC** - how much one click earns on average.
- **%** - the approval rate, the share of leads that get approved.

Compare them together: a high CR with a low approval rate won't make you any money. And remember that these are the platform's overall figures, and your own traffic will have its own.

New offers and rate changes don't show up in the tracker instantly: it takes up to five minutes.

<a id="offer"></a>
## The offer card

Click the name of an offer, and its card opens. At the top are the overall figures and the hold period.

The "Payouts" table shows how much you get for a lead in each country or for each goal: an amount, a percentage or both. If desktop and mobile pay differently, the rates stand side by side under the monitor and tablet icons. The same row has the price, approval rate, CR and EPC.

Below are "Landings" and "Prelandings". The link in a row opens the site, so take a look at it before you choose. The download icon marks the sites you can take for yourself. The rest can only be connected by link.

![Offer card: overall figures, payouts by country, flows on the platform, landings and prelandings](img/offio-offer.png)

<a id="connect"></a>
## Connecting to a flow

The platform has flows of its own, so don't mix them up with the tracker's flows. A platform flow remembers which landing page and prelanding you chose, and gives you a link to them. Without it the offer won't work.

Find the "Flows of this offer on the platform" block on the card. The "Connect" button in its header creates a new flow. If there's a suitable one already, click the same button in its row, so you don't breed identical flows.

In the window that opens, choose:

1. **Connection type** - "By link" or "Locally". How they differ is explained below.
2. **Prelanding** and **Landing** - for a new flow only. The note "link only" means this site can't be downloaded.
3. **How to add** - "As a new tracker flow" or "As a way inside an existing flow". The second is handy for comparing offers or landing pages in one [split test](split.md). The new way starts getting traffic at once, and its share is set by its [probability](split.md#priority).

Click "Connect", and you'll find yourself on the page of a ready-made [flow](flows.md#create).

Some trackers have no platform flows. Then the card doesn't have this block either, and there's a "Connect" button in the row of every landing page and prelanding. When connecting a prelanding, choose the landing page it should lead to.

<a id="link"></a>
### By link

The simplest way: the sites stay on the platform, so there's nothing for you to store or update. The tracker takes the platform's link and puts it into the way of the flow itself. All that's left for you is to choose how to open it: "Redirect", "CURL" or "iframe". These are the usual [methods of working with a link](method.md#available).

![Offer connection window, by link: prelanding, landing page, working method, name and how to add](img/offio-link.png)

> [!WARNING]
> **Important!** The way link contains the tag `sub1={click}`. Lead statuses use it to find their click in the tracker. Don't remove it, and don't put values of your own into `sub1`.

<a id="local"></a>
### As a site on your own domain

Choose "Locally", and the landing page, along with the prelanding, is downloaded into your [sites](sites.md). The way of the flow will open these copies: the prelanding as the first step, the landing page as the [second](split.md#step2).

Check beforehand that you have a working [site storage](sites.md#where): without it the way will appear, but the site in it will be empty. To run traffic to your own address, park a [domain](domain.md#parking), then choose it in the flow or [bind it to the flow](domain.md#glue).

In the connection window, use the **Country** field to say which country you need the site for, and set up the pixels if necessary:

- **No pixels** - the site comes without any pixel code, and the other two boxes are switched off.
- **No JS** - pixels without scripts.
- **Thanks page only** - the pixel fires on the thank-you page only.

![Offer connection window, locally: prelanding, landing page, country, pixel boxes and how to add](img/offio-site.png)

You can also just download a site without connecting it anywhere. Click the download button in its row on the card and choose the country and the pixels, plus the platform flow if your tracker has platform flows. The copy will appear in the "Sites" section. No flow for this offer yet? Create one first with the "Connect" button.

> [!WARNING]
> **Important!** Once a site has been downloaded, the tracker doesn't download it again: for the same platform flow and the same country it takes the existing copy, and any new pixel boxes you tick won't work. The same goes for an empty copy left behind by a failed upload to the storage. If you need a fresh copy, first rename the old one, removing the tag in square brackets at the end of its name. If there are two copies, a prelanding and a landing page, rename both. And pause the way with the empty copy.
>
> And don't give a downloaded landing page to outsiders: it has the API key of the platform account inside.

<a id="flows"></a>
## Flows on the platform

The "All flows" button above the catalog and on the offer card opens all the flows of your platform account, newest first. You can search them and filter them by offer, and each one shows its figures and its link. The pencil changes the name, landing page and prelanding, and the "Connect" button adds the flow to the tracker.

![Flows on the platform: the offer filter, figures, link, pencil and the Connect button](img/offio-flows.png)

The pencil edits the flow on the platform itself, and that affects the ways you've already connected differently:

- **"Redirect" and "CURL"** will lead to the new pages.
- **"iframe"** will, as a rule, go on showing the old page.
- **Downloaded copies of the sites** will stay as they were.

To update a way in the last two cases, connect the flow once more and pause the old way.

If there's one platform account for everybody, the flows in it are shared too: editing someone else's flow changes your colleague's traffic.

You can also move a link from this table into a way by hand, but then add the tag `sub1={click}` to it. It's easier to click "Connect", and the tracker will do it for you.

<a id="errors"></a>
## If something goes wrong

| What happens | What to do |
|---|---|
| "Access to the offers section is not activated" | Wait ten minutes, then write to your administrator |
| "The platform cannot be reached or does not accept the API key" | Try again later. If it keeps happening, write to your administrator |
| "You don't have access to this offer" | Ask your administrator for access |
| "Failed to download the site archive from the platform" | Choose sites that can be downloaded, or connect by link |
| "A platform flow is required to download a site" | Create one with the "Connect" button on the offer card |
| "The platform returned no flow link" | The flow already exists on the platform, so you don't need a second one. Find it in the "[All flows](#flows)" list and connect it from there. If the error comes back, choose another method: redirect, CURL or iframe |
| "Failed to make the site link" | Ask your administrator to check that the platform account has a traffic source and the offer has a landing page |
| The tracker won't let you create a new flow because of the limit | Add the offer [as a way inside an existing flow](#connect) |
| The platform has the leads, but their statuses don't change in the tracker | Check the [tag `sub1={click}`](#link) in the way link. If it's there, write to your administrator |
