# Site storage

Your own site storage greatly expands what you can do with the tracker. You upload landing pages, prelandings and white pages to it and then pick them in flows instead of links. A server of your own also takes over the whole routine of domain parking and tracking. Using such a storage noticeably lowers the chances of your ad campaigns getting banned in some networks.

This page is about the storage itself: where it lives, how to install it and how to work with the list of sites. What has to be inside the archive, where to put `{click}` and `{next}` and how to edit files right in the browser is covered in "[Preparing a site](prepare.md)".

<a id="benefits"></a>
## Site storage benefits

1. Upload ready-made site archives from affiliate networks with all their logic already set up.
2. Use the same site in several flows or ways.
3. Collect separate statistics for each site from all flows at once.
4. Minimize the risk of blocks caused by bad neighbors on the server.

<a id="where"></a>
## Where to keep your sites

There are three options:

- **The tracker's storage.** If the administrator has allowed it, there's nothing to install: open the "Sites" section and upload. Files are edited right in the [file manager](prepare.md#files).
- **Your own storage.** A separate server that is [set up with a single command](#setup). You need it if the shared storage is switched off for you (the tracker will say so: the storage has to be installed and activated) or if you don't want to share a server with neighbors.
- **The team's storage.** If there is one, it replaces your personal storage: the members' sites sit on the team server, and the team lead sets it up. A member of such a team has no "Settings" button in the section. The details are in "[Teamwork](team.md#sites)".

You don't have to choose between them: the tracker takes the team's storage, if there is none - your own, and if that's missing too - the tracker's shared storage.

> [!WARNING]
> **Important!** When the storage changes, the site files don't move anywhere by themselves. First download the archives of the sites you've already uploaded, then switch and upload them again.

<a id="setup"></a>
## Storage setup

The site storage is installed on a clean server running Debian 13 without a control panel. It needs a server to itself: if another site is already running there, the installer will refuse to go on. CPU and memory are not critical here, what matters is enough room for the sites. Ports 22, 80 and 443 must be open from the outside. When choosing a server, you can [use our tips](server.md).

1. Go to the "Sites" section and find the "Setup command" field in the form that opens. If you don't see a form with this command, click "Settings".
2. Connect to your server over SSH as the `root` user. It's a good idea to go through "[Installation tips](#tips)" further down this page first.
3. Copy the setup command from the form and run it on the server. The installation takes a few minutes.
4. When the installation is over, the script shows you the SFTP access to the server (the user `wsvr` and its password) and the storage settings you need. Save them, they'll come in handy later. If you didn't manage to copy them, they are in the file `/root/config.txt`
5. Refresh the settings page in the tracker without saving anything - the script has already filled everything in, there's nothing for you to enter. If you saved empty settings by accident, just fill them in with the data from the previous step.
6. You can't simply go and change this data after the installation. If the user's API key or the storage settings change, there are a couple of things to do, described below in "[Changing keys](#change)".

![Site storage settings: the setup command with the key masked, the checkbox "Site storage is set up and active", the primary domain, control URL, control key and parking IP](img/sites-setup.png)

The storage is installed and ready to go. Your sites will live in the `/var/www/web` folder, and that's where SFTP takes you too. The storage's domains are parked automatically and get an SSL certificate each: it looks for new domains every 15 minutes. There's no need to update the storage by hand, it updates its own code once an hour.

Once the storage is installed, we recommend [parking](domain.md) a domain to it and entering that domain in the settings. It will be used to preview sites over HTTPS instead of a plain connection by IP address.

If you have to enter the settings by hand, here's what each field means:

- **Site storage is set up and active** - without this checkbox the tracker doesn't use your server.
- **Primary domain** - the storage domain your sites open on.
- **Control URL** - the server's address with the protocol at the start and a slash at the end, for example, `http://12.34.56.78/`. Use the IP here: the tracker accepts a domain too, but can't tell the IP from it, and with an empty "Parking IP" field it will point domains at its own shared addresses instead of your storage.
- **Control key** - the one the script showed you. While the field is empty, the tracker uses your ID and API key joined by a hyphen, which is exactly what the gray hint in it shows.
- **Parking IP** - filled in when domains should point not at the storage server itself but, say, at a proxy in front of it. There can be several addresses, separated by commas.

<a id="tips"></a>
### Installation tips

We strongly recommend updating the system before you start the installation. Yes, that's built into the script itself, but some providers ship rather poor builds of Debian, which can glitch while installing an update.

To update the system, run:

```bash
apt update -y && apt upgrade -y
```

Most likely the script will run through, show a few messages about a successful installation and ask for nothing more. But a few problems are possible:

- The update changes the system version a lot. The OS will simply tell you so and ask you to press `Y` to agree. There are no other options anyway.
- New software versions want to overwrite existing configuration files. We recommend keeping the original configs and answering `N`.
- Sometimes the server needs to update the GRUB bootloader (hello, [Inferno](https://cp.inferno.name/aff.php?aff=3858)). During the update you have to pick the disk to install it on. Always pick the disk with the shortest name. For example, if you're offered `/dev/sda` and `/dev/sda1`, your choice is `/dev/sda`. More often than not it also comes first in the list.

<a id="change"></a>
### Changing keys

During the installation your key is written to the storage server: the ID and the API key from the "Profile" section, joined by a hyphen. This is how the storage recognizes the tracker when it uploads, changes and deletes sites. To make that work, the script puts the key into the "Control key" field in the settings.

If you reset the API key in your [profile](profile.md#token), the storage won't know about it. While the "Control key" field is filled in, the tracker talks to the storage with the old key, and everything works as before. With an empty field, though, sites will stop uploading: the tracker will come with the new key. Domains and their certificates don't depend on the key.

It's still worth moving the storage to the new key, and after the old one has leaked it's a must. You don't need to edit files on the server by hand for that: the storage's service files are created by the installer, and manual edits don't survive in them. Just run the installation once more, now with the new key:

1. Open the storage settings and copy the setup command again: it already carries the new key.
2. Connect to the storage server over SSH as `root` and run the copied command. The sites stay where they are during a repeated installation.
3. Refresh the settings page in the tracker without saving anything: the script has filled it in again.
4. [Satellites](tricks.md#satellite) don't need the new key to keep working. But if you reinstall them as well, so that the old key doesn't linger there either, don't forget the word `satellite` at the end of the command.

> [!WARNING]
> **Important!** On a satellite, don't lose the word `satellite`. Without it the satellite will be written into your account as your main storage, and the tracker will start uploading sites to it. If that has happened, run the regular setup command on the main storage once more: its sites will stay, and the settings will come back.

> [!NOTE]
> Don't put a key of your own invention into the "Control key" field: the storage doesn't know it and will stop accepting sites. If you already have, run the installation again, and the script will put the right one back into the settings.

<a id="tricks"></a>
## Front servers and storage networks

One server isn't always enough. You can put front servers or the PrivateFlare service in front of the storage, so that domains show the world someone else's address instead of the storage's, and multiply the storage itself across several servers in different parts of the world. All of this is described in "Storage tricks": [front servers](tricks.md#front), [PrivateFlare](tricks.md#privateflare) and a [network of several storages](tricks.md#network). Start with the regular installation described above.

<a id="add"></a>
## Adding and updating a site

To create a new site, click the "Upload new site" button, enter its name and [type](#types) and choose the archive you want to upload. Instead of an archive you can give a link, and the tracker will [download the site itself](#mirror). With neither of the two it creates an empty folder on the server, which you fill through the [file manager](prepare.md#files) or, on your own storage, over SFTP.

![The "Upload new site" window: name, the type "Black: only in ways", the file field, the URL field and the hint below them](img/sites-add.png)

The archive must be a ZIP with the main page `index.php` or `index.html` in its root. The tracker throws out service junk like the `__MACOSX` and `.git` folders while unpacking, and removes a single wrapping folder. Everything else that has to be in the archive and on the pages of the site is described in "[Preparing a site](prepare.md)".

You don't have to hunt for the ready-made landing pages and prelandings of offers and upload them by hand: the offer platform will [download them into your sites itself](offio.md#local).

To update a site, open its settings and attach a new archive. It unpacks over the old one: files with the same names are replaced, the rest stay where they are, so delete whatever is no longer needed in the file manager.

If the tracker says that the storage did not confirm the upload, that doesn't yet mean the site hasn't been uploaded. The tracker waits 15 seconds for the storage's answer, and a large archive or a slow server may not fit into that. Check the site files in the file manager and upload the archive again if needed. Your own storage accepts archives of up to 128 MB, but the tracker's own limit may be stricter.

<a id="mirror"></a>
## Downloading sites

Sometimes you may need to download an existing site by its link and set it up for work by hand. You can start the download by link both when creating a site and when editing it.

> [!WARNING]
> **Important!** The server will try to download the entire site. It won't stop at the one page you give it. Never give it links to large sites, such as news resources.

In the form for creating or editing a site, put the link to the target site into the "URL" field and don't attach a file: if both are there, the archive is uploaded. Ideally, the link should contain no redirects and lead straight to the resource you want to download. The download may take up to 10 minutes, and its size is limited to 100 MB. The site's previous files are deleted before the download.

The download runs in the background, so look for the result a little later in the file manager.

A downloaded site is a copy of what a browser would see: pages, styles, scripts and pictures. The main page is saved as `index.html`. There's no server side in the copy: the order handler of someone else's site is not downloaded, and the forms and links still lead where they led for the previous owner. So a downloaded site is only a blank to work on. What to do with it next is covered in "[Preparing a site](prepare.md)".

<a id="types"></a>
## Site type

The type decides which list the tracker offers the site in:

| Where you choose the site | Types on the list |
|---|---|
| [Trafficback](filter.md#trafficback) | White |
| A way, including when a flow is created | Black, Preland |
| [Second step](split.md#step2) | Black, Landing |

A site with no type is offered everywhere. Note: the form says that "Black" is only for ways, but it's there on the second step as well.

<a id="list"></a>
## The list of sites

The "Sites" section shows all your sites with their addresses and the figures from all flows at once. CR, EPC and approve are counted over the last three days, cash over all time, and a hold counts as an approve. Only the first step is counted here: a landing page that works as the second step will show zeros in the list, so look it up with the statistics button. You can find a site by its name, its number or simply by its address copied from the browser, and filter the list by type as well.

![The list of sites: search and type filter, the "Upload new site" and "Settings" buttons, five sites with addresses, types, figures and buttons in each row](img/sites-list.png)

The buttons in a row open the site itself, its statistics and the [file manager](prepare.md#files), download the whole site as a ZIP archive, change the settings and delete the site.

The site's address in the list is its direct address in the storage, good for a preview only. The tracker takes no part in such a view, and the macros on the page stay plain text. Send traffic to the link of a flow that has the site chosen in a way.

> [!WARNING]
> **Important!** Deleting a site wipes its files too, and there's no getting them back. The ways and trafficback where it is chosen won't change by themselves: switch them to another site first, then delete.

<a id="sites"></a>
## Preparing a site

Uploading the archive is half the job. On a landing page every order form has to carry the click ID, the `{click}` macro, and on a prelanding every link to the landing page has to be the `{next}` macro. Without them the site will open, but the tracker won't know whose lead it is, and the visitor won't reach the landing page.

How to do that, what to edit the files with and how to check the result is told step by step in "[Preparing a site](prepare.md)". For the most impatient there's a [short checklist](prepare.md#sitesbreif).
