# Filter file

The easiest and most convenient way to install the filter on a site is to download a ready-made filter file. It's generated for you automatically, depending on the settings you've chosen.

<a id="download"></a>
## How to download the file

The file is called `index.php`, and there are two ways to get it:

- with the "Save and download file" button in the [campaign settings](start.md#settings): the settings are saved and the file downloads right away,
- with the download button in the campaign's row in the [list](start.md#campaigns): it's the same file, made from the settings already saved.

![A campaign row in the list with the buttons for statistics, copying, downloading (the arrow down), settings and removal](img/code-download.png)

> [!WARNING]
> **Important!** If you change the working method of the dummy site or the target site, you need to download the new filter file again! If you change other settings, such as links or filters, there's no need to download a new file.

The address of the dummy site, though, is also written into the file itself, in case the tracker doesn't answer. So after changing the dummy site, a fresh file won't hurt.

The file contains your API key, so don't give it to anyone. If you [change your API token](profile.md#token), the old files stop working: download them again for all your campaigns and replace them on your hosting.

<a id="targets"></a>
## What are the target and dummy sites?

The **target site**, sometimes called the "black" site, is your valuable resource, to be shown to visitors and hidden from bots, spammers and intruders. The **dummy site**, or "white" site, is what intruders and bots see instead of the target site: a fake site, an error page, someone else's resource or a honeypot. For either of them, when you work with a URL, enter the full link with `https://` at the beginning, and when you work with a file, enter the relative path to the file rather than a link to it.

<a id="methods"></a>
## Site working methods

The method decides how the file delivers a site to the visitor. You choose it separately for the target site and for the dummy site, and the file is generated to match. Here is what the visitor gets with each one, and the details and fine points are in the [Filter campaign methods](method.md#campaign) section.

- [Redirect by this URL (302)](method.md#http302) - goes straight to your link: a plain redirect, the most familiar choice.
- [Redirect and glue domain (301)](method.md#http301) - goes to the link too, but the redirect is "permanent", so the browser remembers it.
- [Redirect via separate page (meta)](method.md#redirect) - sees a loading spinner for a second and moves on to the link.
- [Redirect via script (JS)](method.md#jsgo) - gets an empty page, and half a second later a script whisks them off to the link.
- [Open file with this name](method.md#include) - stays on your domain and sees the page from a file on the same hosting.
- [Show this URL in iframe](method.md#iframe) - stays on your domain while another site fills the screen in a frame, if that site allows it.
- [Show the contents by URL (curl)](method.md#curl) - sees someone else's page under your domain, pictures and styles included.
- [Show the contents by URL without changes](method.md#proxy) - the same, but the page is served as it is, so its pictures and styles need full addresses.
- [Connect to WordPress](method.md#wordpress) - sees your WordPress site with the filter built in. The method fits only one of the two sites.
- [Show blank page](method.md#blank) - sees nothing at all, just an empty page.

In both links and file names, the `{geo}` macro is replaced with the visitor's two-letter country code: for example, `black-{geo}.php` will open the `black-fr.php` file on a visit from France.

<a id="upload"></a>
## Where to put the file

Upload `index.php` to the folder of the domain your ads lead to, usually the root of the site. If it already has an `index.php` of its own, rename that one first, or the new file will overwrite it. The hosting needs PHP with cURL and has to be able to reach the tracker. Going to build the filter into WordPress? Read about [that method](method.md#wordpress) first.

On every visit the file asks the tracker what to show. If it gets no answer, it shows the dummy site, and if the dummy site field is empty, the `home.html` file. With redirects, IFrame and cURL, the parameters from the visit's address are added to the links of the target and dummy sites, and cURL passes form data on as well.

<a id="test"></a>
## How to check that the filter works

1. To be sure of seeing the target site, switch the campaign to the "Training: always show target site" [mode](start.md#modes) or add your IP to the "[IP white list](start.md#lists)". In training mode the filter checks everyone as usual and logs the real result, but shows what the name of the mode says.
2. Open your domain. If the "[Check ad click ID](start.md#extra)" setting is on, add `?gclid=test` to the address.
3. Look up the result in the [visit log](visits.md#log): the [reason](visits.md#reasons) tells you which setting didn't let you in. A fresh visit may take a while to show up there.

You always see the dummy site and the log is empty? Then the file gets no answer from the tracker, or the campaign is paused, or the log is off or records target visits only. "[Trash visits](start.md#extra)" and the [schedule](start.md#schedule) can send your test to the dummy site too.

All checked? Switch back to the "Automated: filter is enabled" mode: while training with the target site is on, everyone sees it, bots included.
