# Storage tricks

A single site storage lasts exactly until the first complaint, the first dead server or the first traffic from the other side of the world. That's where the tricks begin: you can multiply the storage, hide it behind a proxy, or do both at once. This page covers three ways: a network of several storages, front servers and the PrivateFlare service. The regular storage installation is described in "[Site storage](sites.md#setup)", and that's the place to start.

<a id="choose"></a>
## What to choose

Normally a domain points straight at the storage, and its address is visible to anyone who knows how to use the `ping` command. A front server and PrivateFlare stand between the visitor and the storage and show the world their own address instead.

![Three ways for a visitor to reach a site: straight to the storage, through a front server and through PrivateFlare. In the last two cases the visitor doesn't see the storage's address](img/tricks-scheme-hide.png)

A satellite works differently. It isn't a proxy but one more storage with a full copy of your sites, which serves visitors by itself.

| | Satellite | Front server | PrivateFlare |
|---|---|---|---|
| What it is | A full copy of the sites, works on its own | A proxy, there are no sites on it | The same proxies on your servers, but with a shared control panel |
| Hides the main storage | Yes, if the domains sit on satellites only | Yes | Yes |
| The main storage is down | Opens the sites it has managed to receive | Doesn't work, serves only pictures and styles from the cache | Doesn't work, serves only what is left in the cache |
| What server it needs | Debian 13, a disk big enough for all the sites | Debian 13, 1 core, 1 GB of memory and 10 GB of disk will do | Any server the service supports |
| Certificates | Issues them itself | Issues them itself | Issues them itself |
| Cache of pictures and styles | Not needed, the files are right on it | Yes | Yes |
| One domain on several servers | No | No | Yes, with a certificate on each |
| What you pay for | The server | The server | The servers and a subscription |

In short:

- Take a **satellite** when you need to survive the death of a server or want a server closer to your audience.
- Take a **front server** when you need to hide the storage and put a cheap server you won't miss in the way of complaints.
- Take **PrivateFlare** when one domain has to work on several servers at once and you don't mind paying a little for it.

The ways combine: a front server can stand in front of a satellite, and some domains can live on satellites while the rest go through a front.

> [!WARNING]
> **Important!** None of these ways replaces the tracker itself. Every server on this page asks the tracker on every click where to send the visitor. If the tracker is down, everything is down.

<a id="network"></a>
## A network of several storages

The tracker knows only one storage per account or per team: that's where it uploads sites and where it edits them. Let's call it the main one. Satellites get their copies of the sites from the main storage, and the tracker doesn't even suspect they exist.

![A storage network: the tracker uploads sites to the main storage, which copies them to two satellites every three minutes. Some domains point at a satellite directly, others reach the other satellite through a front server](img/tricks-scheme-network.png)

You don't have to point any domains at the main storage at all: visitors are received by the satellites, on their own or through a front server. Here's how it works:

- Every three minutes the main storage copies the folder with the sites to each satellite. The whole of it, and one way only.
- A domain can be parked to any server of the network. The server finds out from the tracker which domains point at it and issues certificates for them itself.
- Server settings and certificates are not copied: each server has its own.
- If one satellite is unreachable, the others keep getting their copies as if nothing had happened.

You can put a satellite in the country your traffic comes from: the sites will open faster for the visitors.

> [!WARNING]
> **Important!** The copy is exact: anything that isn't on the main storage is deleted from the satellite. That includes the files a site has written itself: order logs, saved leads, uploaded pictures. In three minutes they'll be gone. Keep nothing on a satellite and send leads to the affiliate network right away.

Hence three simple rules:

1. Upload and edit sites only through the tracker or on the main storage. An edit made on a satellite will live no longer than three minutes.
2. A new site reaches the satellites in the same three minutes. Don't send traffic the very second you've uploaded the archive.
3. There must be only one main storage. Two servers that copy sites to each other delete everything new from each other.

<a id="satellite"></a>
## Installing a satellite

You'll need one more clean server running Debian 13 without a control panel, with enough disk space for all your sites. [Our tips](server.md) will help you choose.

1. Open the "Sites" section and find the "Setup command" field - the very command you installed the main storage with.
2. Connect to the new server over SSH as `root` and run this command with the word `satellite` added to the end. If the command ends with the word `teamwork`, replace it with `satellite`. It should look like this:

    ```bash
    wget -q -O track.sh https://cpa.st/setup/track.sh && bash track.sh domain.com 1-q1w2e3r4t5y6u7i8o9p0 satellite
    ```

3. Wait for the installation to finish and find, at the very end of the output, right above the message `Saved in /root/config.txt`, the line with the satellite's address and the password for copying. Save it:

    ```
    12.34.56.78 p0o9i8u7y6t5r4e3w2q1
    ```

    If SSH on the server runs on a non-standard port, the port comes at the end of the line too, after the password. Copy the whole line. If you were too slow, it's in the file `/root/config.txt`.

4. Check that the satellite lets you in over SSH with a password: that's exactly how the copies arrive, as the user `wsvr`, and many providers switch password login off in their builds of Debian. The setup script doesn't touch this setting. Run:

    ```bash
    sshd -T -C user=wsvr | grep passwordauthentication
    ```

    The answer `passwordauthentication yes` means everything is fine. If it says `no`, allow the password for `wsvr` alone, and the rest of the login settings will stay as they were:

    ```bash
    printf 'Match User wsvr\n\tPasswordAuthentication yes\n' > /etc/ssh/sshd_config.d/00-wsvr.conf
    sshd -t && systemctl reload ssh
    ```

    This file overrides both the main `/etc/ssh/sshd_config` and the provider's settings in the same folder. Repeat the check: now it should say `yes`.

The word `satellite` tells the script that the server is an auxiliary one: it doesn't report itself to the tracker, and the storage settings in your account stay the same. There's nothing to update and no checkboxes to clear.

> [!WARNING]
> **Important!** Don't lose the word `satellite`. Without it the new empty server will be written into your account as your main storage. If that has happened, run the regular setup command on the previous storage: its sites will stay, and the settings will come back.

<a id="sync"></a>
## Syncing with the main storage

Now the main storage has to be told about the satellite, and the copying has to be switched on. Right after the installation it is off. Everything is done on the main storage as `root`.

1. Open the list of satellites:

    ```bash
    nano /root/rsync-nodes.txt
    ```

    Add the line the script showed you, without the hash `#` at the start. One satellite - one line. Save the file with `Ctrl+O` and `Enter`, close it with `Ctrl+X`.

2. Check it without waiting for the schedule:

    ```bash
    bash /root/rsync-push
    ```

    The command stays silent when all is well and prints errors on the screen when it isn't. Silence is success, as long as the satellite's line is in the list. The first copying may take a long time: wait for it to finish. But if a scheduled copying is already running, the command will also exit silently, having done nothing.

3. Switch on the scheduled copying. Run `crontab -e` and remove the hash `#` at the start of this line:

    ```
    */3 * * * * bash /root/rsync-push >/dev/null 2>&1
    ```

    Save and close the file. From this moment on the satellite is updated every three minutes.

4. Later you can look into the copying log like this:

    ```bash
    journalctl -t rsync-push
    ```

The main storage logs in to the satellite over SSH with the password from the line you saved. So the SSH port on the satellite must be open and password login for `wsvr` allowed. How to check that is in the [last step of the installation](#satellite). If you're used to closing everything in sight on your servers, the satellite will have to be spared.

> [!WARNING]
> **A common mistake**: the satellite was reinstalled on the same IP address, and the copies stopped arriving. The main storage remembers the previous server and doesn't trust the new one. On the main storage, run the command `ssh-keygen -R 12.34.56.78` with the satellite's address and start the copying once more. If SSH runs on another port there, the address is written like this: `ssh-keygen -R "[12.34.56.78]:3333"`.

<a id="central"></a>
## If the main storage is the tracker itself

This part is only for those who have `root` access to the server of the tracker itself. Everyone else can safely skip it.

Satellites can be connected to the storage built into the tracker as well. This way you hand a network of servers to all the users who have no storage of their own.

1. Install the satellites [as described above](#satellite): with the same command from your account and the word `satellite` at the end. No separate key of the central storage is needed for this, yours will do.
2. The file `/root/rsync-nodes.txt` and the script `/root/rsync-push` are already there on the tracker's server. Put the satellites' lines into the list and check the copying with the command `bash /root/rsync-push`.
3. The schedule line, however, isn't there at all, so there's nothing to uncomment. Run `crontab -e` and add it yourself:

    ```
    */3 * * * * bash /root/rsync-push >/dev/null 2>&1
    ```

4. The parking addresses for all users are set in the "Control - Settings - Advanced" section, in the "Tracker settings" block, in the "Parking IP addresses" field. Enter the satellites' addresses there, and if domains can be parked to the tracker's server too, its address as well: only the addresses from the list will be shown.

<a id="parking"></a>
## Handing out addresses for domains

The servers are up, the copies are flowing. All that's left is to point domains at them. That's the job of the "Parking IP" field in the storage settings: enter the servers' addresses in it, separated by commas or spaces, and save.

![Site storage settings: the setup command with the key masked, the primary domain, control URL and control key, and three addresses separated by commas in the "Parking IP" field](img/tricks-ips.png)

After that the "Domains" section will show all the addresses from the list, and the "DNS entries" button will offer one of them, a random one, for the record. This way new domains spread across the network by themselves, and you don't have to remember which server already has too many. For more on which addresses the tracker shows, see "[Where to park?](domain.md#ip)".

![The "Your parking IPs" strip with three addresses and the "DNS entries" window offering a single A record with the first of them](img/tricks-dns.png)

> [!WARNING]
> **Important!** When the "Parking IP" field is filled in, the tracker shows only the addresses from it. The main storage's address disappears from the list: enter it too if you want to park domains to it as well. Or don't, if you want to [hide it](#hidden).

**One domain - one address.** Don't try to give a domain several A records at once with the addresses of satellites, front servers or the storage, so that it "balances" between them. The tracker remembers one server per domain, so at every check it will see now one, now another, and the status will keep jumping to "Wrong!". Worse still, only one of the servers will request the certificate, and on the others visitors will see a browser warning.

The rule doesn't apply to PrivateFlare nodes: there one domain [can be pointed at several nodes at once](#privateflare).

Park the domain as usual, put the offered address into the A record and click "Check" in the domain's row. The server looks for new domains itself and requests a certificate within 15 minutes.

<a id="front"></a>
## Front server

A front server is a reverse proxy in front of the storage. The visitor comes to it, and it silently passes the request on to the storage and returns the answer. There are no sites on it, but it's good for three things:

- **It hides the storage's address.** Only the front's address is visible from the outside.
- **It takes the complaints on itself.** People complain about the address the domain points at. If the provider shuts the front down, the storage with all its sites stays intact.
- **It issues certificates itself** for the domains that point at it.

The tracker still detects the visitor's address and country correctly: filters and statistics don't suffer.

You can have as many front servers as you like, but each domain lives on only one of them. A good habit is to keep one front for white offers and another for everything else, so that a complaint burns only one address.

<a id="front-setup"></a>
### Installing a front server

You need a separate clean server running Debian 13 without a control panel. The weakest one will do: one core, 1 GB of memory and 10 GB of disk. A front can't be installed on the server of the storage or the tracker.

1. Open the storage settings and find the "Front server" block below them. It holds a ready-made command that looks like this:

    ```bash
    wget -q -O setup.sh https://cpa.st/setup/front-tr.sh && bash setup.sh 12.34.56.78 "https://domain.com/api/tracker/domains.raw?id=1-q1w2e3r4t5y6u7i8o9p0"
    ```

2. Look at the IP address in the command: this is the server the front will ask for sites. It should be the address of your storage.
3. Connect to the new server over SSH as `root` and run the command. A happy ending looks like this: `Done. Certificates are being requested in the background`.
4. Enter the front's address in the "[Parking IP](#parking)" field **instead of** the storage's address and save the settings.

![The "Front server" block with the ready-made setup command: it holds the storage's address and the link to the list of domains with the key masked](img/tricks-front.png)

The tracker takes the address for the command from the "Control URL" field. If the storage isn't marked as set up and active, or the URL holds a domain rather than an IP, the command will carry the address of the tracker's own storage. Fix the settings, save them and only then copy the command.

Two handy tricks follow from this:

- **A front in front of a satellite.** Replace the IP in the command with the satellite's address, and the front will take the sites from it.
- **A front without a storage of your own.** If you use the tracker's storage, run the command as it is: the front will stand in front of it. The "Parking IP" field isn't used in this case, so the tracker won't suggest the front's address: put it into the DNS records yourself.

<a id="front-move"></a>
### Moving a domain to a front

1. Change the IP address in the domain's A record to the front's address. If the domain has a record for `www`, change that one too, and delete the old AAAA record.
2. Wait for the DNS to update.
3. Click "Check" in the domain's row in the "Domains" section. After the move the tracker will show "Wrong!" once - that's normal, click again.

The front will request the certificate itself within 15 minutes. Do click the button, though: the tracker rechecks domains on its own only once every 12 hours, and all that time the list will show an outdated status. How the certificates are coming along can be seen on the front with the command `journalctl -t webssl`.

A front works behind Cloudflare in Full mode too: while the domain has no certificate of its own yet, it answers with a temporary one.

<a id="front-cache"></a>
### Cache and a change of address

The front remembers pictures, styles, scripts and fonts for 30 minutes and serves them itself without bothering the storage. Pages are never cached, so text edits and macros show up at once. If you've replaced a picture and the old one stubbornly stays on the site, clear the cache on the front as `root`:

```bash
bash /root/uncache
```

> [!WARNING]
> **Important!** If the storage's IP address has changed, the front will keep knocking at the old one. Save the new address in the storage settings, take a new command from your account and run it on the same front once more. A clean installation isn't needed for that.

<a id="privateflare"></a>
## PrivateFlare

[PrivateFlare](https://docs.privateflare.com/) is a paid service that turns your servers into the same kind of proxies in front of the storage. You install its client on your servers, and they become nodes. A node, like a front server, hides the storage, issues certificates itself and caches pictures and styles. The tracker can add parked domains to the service by itself and finds out the nodes' addresses by itself.

The main difference from a front server: every domain works on all your nodes at once and has a certificate on each of them. So one domain can be pointed at several nodes at the same time: add an A record for each.

![One domain is pointed at several PrivateFlare nodes at once, and each node passes requests on to the storage](img/tricks-scheme-pf.png)

What this gives you:

- Visitors spread across the nodes, and the load is shared between the servers.
- If one node gets blocked, it's enough to remove its A record. The domain will keep working on the others.
- Nodes can be placed in different countries. For visitors to land on the nearest one you'll need GeoDNS on PrivateFlare's DNS servers: regular A records take no account of distance.

The tracker doesn't care how many nodes a domain has. Whichever of them the check goes through, it ends up on the same storage, and it's the storage that answers the tracker. That's why the domain's row in the "Domains" section shows the address of the storage, not of a node, and the "Wrong!" status doesn't appear. Visitors don't see this address.

The service is paid: the plan depends on the number of active domains, and the money is charged from the balance every day. The number of nodes is unlimited, but you rent the servers for them yourself. For current prices and fine points, see the [service documentation](https://docs.privateflare.com/).

<a id="pf-node"></a>
### What to do in PrivateFlare

1. Sign up in the service's panel and activate the account with the link from the email.
2. Open the "Nodes" section, click "Add new", think of a name for the node and copy the setup command.
3. Run the command as `root` on a clean server. In about a minute the node will appear in the panel with the "Online" status. The server has to be a separate one: neither a storage nor a front.
4. Open the user menu at the top right and choose "Get API key". The tracker will need this key.

Nodes are installed on Debian 11-13, Ubuntu 22.04-26.04, Rocky Linux and AlmaLinux 8-10, CentOS Stream 9-10.

<a id="pf-tracker"></a>
### What to do in the tracker

Open the storage settings and find the "Private Flare" block. If it isn't there, the administrator hasn't allowed users to set the service up themselves. You don't need a storage of your own for this: the tracker will point the domains at your personal storage, the team's or the tracker's, depending on what you have.

1. Enter the key in the "API-key" field.
2. Tick "Enable syncing of parked domains with PrivateFlare" and "Automatically fetch parking nodes IP addresses".
3. In the "Caching" field choose "Default": this is the recommended level.
4. Save the settings. If the key works, the "Balance" line will appear in the block.
5. Clear the "Parking IP" field and save once more. The nodes' addresses are filled in by themselves only when this field is empty.
6. Open the "Domains" section: it now shows the addresses of your nodes. Point the domain's A record at one of them or at several at once and click "Check". The "DNS entries" button offers only one address, add the other records yourself.

![The "Private Flare" block: domain syncing and fetching of node addresses are on, caching is "Default", and below them WEBP conversion, minification and the HTTPS redirect are ticked](img/tricks-pf.png)

From here on the tracker works by itself. A new domain gets into the service within a few minutes and is pointed at your storage right away. Delete a domain in the tracker, and it's deleted in the service too. Only nodes with the "Online" status get into the list of addresses, and the list is refreshed every five minutes.

What's worth knowing in advance:

- **Keep an eye on the service balance.** While it's negative, you can't manage domains and nodes either in the service's panel or through the API: new domains don't get into it, and instead of the nodes' addresses the tracker shows the storage's address again.
- **The tracker dictates the domain's settings.** The tracker writes the storage's address, the tags, the caching and the three switches from the block into the service itself. If you change them in the PrivateFlare panel, it will put everything back. Change them in the tracker. Your other domains in the service, the ones the tracker doesn't have, it leaves alone.
- **The "Control URL" field must hold an IP address.** If it holds a domain, the tracker won't learn the address of your storage and will send the domains to the tracker's own storage.
- **The team's PrivateFlare replaces your personal one.** If the service is set up for the team, your domains go through it.
- **The `www` subdomain doesn't work through PrivateFlare.** Park the domain without it.
- **With Cloudflare in front of PrivateFlare**, switch off the conversion of images into WEBP, the minification and the redirect to HTTPS: all three are on by default. In Cloudflare itself, choose the Flexible mode. Otherwise you'll get an endless redirect.

<a id="more"></a>
## Ready-made setups

Three recipes put together from what is described above.

<a id="move"></a>
### Moving to a new storage without re-uploading

With a regular change of storage the site files don't move by themselves: you have to download them and upload them again. A satellite spares you this joy.

1. Install the new server [as a satellite](#satellite) and [switch on the copying](#sync).
2. Wait until all the sites are on the new server: the command `du -sh /var/www/web` should show about the same size on both servers, and there should be no fresh errors in the copying log. From this moment until the end of step four, upload and edit nothing.
3. On the old storage, run `crontab -e` and put the hash `#` back at the start of the line with `rsync-push`: the copying will stop.
4. On the new server, run the regular setup command from your account, this time without the word `satellite`. The site files will stay in place, the server will become the main storage, and the control URL and key in your account will update by themselves.
5. Check the "Parking IP" field: it has stayed the same. Remove the old storage's address from it and enter the new one.
6. If you had other satellites, move their lines to `/root/rsync-nodes.txt` on the new server and [switch on the copying](#sync) there.
7. If you have front servers that pointed at the old storage, take a new command from your account and [run it on each of them](#front-cache).
8. Domains parked straight to the old storage won't move by themselves, and neither will the "Primary domain". Change their A record to the new address and click "Check". Only then switch the old server off.

> [!WARNING]
> **Important!** The order of the steps can't be changed. First we stop the copying on the old server, then we make the new one the main storage. Otherwise the old storage will go on copying its files to the new one every three minutes and will delete everything you've uploaded since the move.

The same way gets you back to work if the main storage has died. Take any living satellite and start from step four: the sites are already on it.

> [!WARNING]
> **Important!** If the dead server suddenly comes back to life, switch the copying off on it at once, as in step three: it will wipe everything fresh on the new storage. And never connect living satellites to an empty storage: in three minutes they'll be empty too.

<a id="hidden"></a>
### A hidden main storage

The main storage doesn't have to receive visitors at all. Let it lie quietly in the shade and hand out copies.

1. Don't park a single domain to it.
2. Leave only the addresses of satellites and front servers in the "Parking IP" field.
3. Park the "Primary domain", the one site previews open through, to a satellite as well.

After that the main storage's address doesn't show up in a single DNS record, and there's simply no one to complain about it.

<a id="spare"></a>
### A spare front server

A front is installed with a single command, but at the moment of a ban even ten minutes of installation feel like an eternity. Set up a spare one in advance and don't point any domains at it. When the main front gets blocked, all that's left is to change the domains' A record and click "Check". And to replace the fallen front's address in the "Parking IP" field with the spare's, so that new domains go to it from now on.

<a id="trouble"></a>
## If something doesn't work

Well, if it doesn't work, you shouldn't have been playing tricks in the first place! One honest storage with one address doesn't behave like that. But since you're here and it's too late to retreat, here are the most common causes.

| What happened | What's wrong and what to do |
|---|---|
| Sites don't appear on the satellite | The line in the main storage's schedule still starts with `#`. Or the SSH port on the satellite is closed, or password login is forbidden. Run `bash /root/rsync-push` by hand and read what it complains about |
| The copying log swears about a "host key" | The satellite was reinstalled on the same address. On the main storage, run `ssh-keygen -R` with its IP address, [details above](#sync) |
| Files have vanished from the satellite | They weren't on the main storage. Everything a site has written on the satellite itself is deleted at the next copying |
| The domain gets "Wrong!" again and again | The domain has several A records, and they lead to different satellites, front servers or the storage. Leave one. Several records for PrivateFlare nodes don't behave like this |
| No padlock on a front or a satellite | The DNS hasn't updated yet, or you didn't click "Check" after the move. After that, wait up to 15 minutes |
| An old picture on the site | The front server's cache lives for 30 minutes. Clear it with the command `bash /root/uncache` |
| PrivateFlare node addresses aren't shown | The "Parking IP" field is filled in, no node is online, or the service balance has run out of money |
| Domains don't appear in PrivateFlare | Check the key and the sync checkbox. If everything is right, ask the administrator: until a PrivateFlare API key is set in the tracker's general settings, personal sync doesn't work either |
| Nothing works with PrivateFlare at all | Check whether you've forgotten to pay for the subscription. The service is paid, and with a negative balance everything may stop working at once: the management in the panel, the domain sync and the node addresses in the tracker |
| Endless redirect | The redirect to HTTPS is on both in Cloudflare and in PrivateFlare. Switch it off in the "Private Flare" block |
