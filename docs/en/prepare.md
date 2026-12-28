# Preparing a site

An archive from an affiliate network becomes a working site with tracking in a few edits. The archive has to be packed properly, every order form has to send the click ID, and every link on the prelanding has to lead to the landing page through the tracker. This page tells you what to put where, what to edit the files with and how to make sure everything works before traffic hits the site.

The storage itself, uploading an archive and the list of sites are described in "[Site storage](sites.md)". No time to read it all? Start with the [checklist](#sitesbreif).

<a id="roles"></a>
## What kind of site are you preparing

The site's role decides what it must contain and which [type](sites.md#types) to give it on upload:

| Site | What it must have | Type |
|---|---|---|
| **Landing page** - a page with an order form | `{click}` in every order form | "Black" if it works alone, or "Landing" if it stands as the [second step](split.md#step2) after a prelanding |
| **Prelanding** - a page that leads up to the landing page | `{next}` in every link to the landing page | "Preland" or "Black" |
| **White page** - what moderators and bots see | nothing | "White" |

One and the same site can be both: a page with [conditional blocks](#next) shows the link onward in a way with a second step and the order form in a way without one.

<a id="sitesbreif"></a>
## In short: the checklist

1. Upload as a ZIP archive. The main files go in the root of the archive, not in a subfolder, otherwise you'll get a white screen (a single wrapping folder is removed by the tracker itself). Name the main file `index.php` or `index.html`.
2. On the **landing page**, put the click ID into a hidden field with the value `{click}` (use the field name your affiliate network accepts) like this:

    ```html
    <input type="hidden" name="sub1" value="{click}" />
    ```

3. On the **prelanding**, change the links to the `{next}` macro like this:

    ```html
    <a href="{next}"> ... </a>
    ```

    In a [downloaded bundle](#next), use `{local}` instead of `{next}`.

4. Be sure to groom the site: add the [scroll script](#paths) for #-links, add your pixels, check that AJAX forms and API files send our click ID.
5. Open the site through the flow link and place a test order.

**Important!** The site will not start working well all by itself, it **absolutely has to** be checked and prepared!

What follows is the same thing, but in detail and with the reasons why.

<a id="archive"></a>
## The archive

The site archive must be uploaded in ZIP format. The root of the archive must contain the file `index.php` or `index.html`, which will be the main page of the site. Repack RAR and 7z archives as ZIP.

> [!WARNING]
> **Common error**: after the upload, the site's address shows a white screen or a `403 Forbidden` error. This means your site was not in the root of the archive but was tucked into a subfolder with something else lying next to it in the archive (a single wrapping folder is removed by the tracker itself). Unpack the archive, go inside the folder with its contents, select all the files and click "Compress" or "Add to archive". Such an archive will hold all the files right in the root directory, not in a subfolder.

Take a look inside before you pack:

- **One main page.** If the archive holds both `index.php` and `index.html`, keep the one that actually works and delete the other.
- **Letter case matters.** On the server `Style.css` and `style.css` are two different files. A site that never lost its styles and pictures on your computer may lose them on the server: check that the names in the code and the names of the files match letter for letter.
- **Names in Latin letters, no spaces.** Files like `My photo 1.jpg`, or with Cyrillic in the name, will upload along with the archive, but the [file manager](#files) won't be able to open, download or delete them. And frankly, Cyrillic and spaces in file names are bad form: we frown upon that, shame, shame.
- **Nothing extra.** Sources, mockups and other people's archives inside the archive only eat up space and upload time.

How to upload the finished archive is covered in "[Adding and updating a site](sites.md#add)".

<a id="click"></a>
## The click ID on a landing page

For tracking to work correctly, the click identifier has to be added to all the forms of the site. The `{click}` macro is responsible for it. For example, in a form you need to create a hidden field like this:

```html
<input type="hidden" name="sub1" value="{click}" />
```

When a visitor opens the page, the tracker puts the real click ID in place of the macro. The form sends it along with the name and phone, the order handler passes it to the affiliate network, and the network returns it in the [postback](postback.md). That's how the tracker learns which click a lead belongs to. No click ID - the lead won't be tied to a click, and you won't see it in the statistics.

What you need to do:

1. **Find out the field name.** The name `sub1` in the example is a stand-in: every network has its own. Open the flow settings, choose your network in the "[Integration](postback.md#integration)" block and copy the ready-made "Hidden field example to put into your site form". If the network isn't on the list, ask your manager which parameter it takes your click ID in.
2. **Put the field into every form.** A landing page usually has several: at the top, at the bottom, in a pop-up. The field has to sit inside the `<form>` tags of each of them. A form you missed means leads without a click.
3. **Check that the handler sends it.** The form is received by a separate file of the site, for example, `order.php` or a file in the `api` folder. Macros in it are [not filled in](#macros), it gets the click ID from the form alone. In network archives the handler usually takes the right field and passes it on already. If it's home-made, make sure the field with your name gets there.
4. **Check the AJAX forms.** If a form is sent by a script without reloading the page, the script must pick up all the fields of the form, not just the name and phone. A hidden field the script knows nothing about goes nowhere.

The form must name the handler's address: `action="order.php"`, not an empty `action`. A form with no address sends its data back to the flow link: the tracker records one more click and shows the page again, and the order handler gets nothing.

A landing page that stands as the second step after a prelanding is prepared in exactly the same way: the click ID is the same on both steps.

<a id="next"></a>
## Links on a prelanding

If the site is used as a prelanding together with the "[second step](split.md#step2)", replace the links with the `{next}` macro like this:

```html
<a href="{next}"> ... </a>
```

The tracker puts the link to the landing page chosen as the second step of the same way in place of the macro. Replace all the links and buttons that should lead to the landing page: on a prelanding from a network they usually hold the address of that network's landing page, a stub like `#` or the network's own macro. A link you missed will take the visitor past the tracker or nowhere at all.

Things to keep in mind:

- **Through the flow link, use `{next}`.** It works from anywhere. It has relatives: `{local}` keeps the visitor on the same domain, `{direct}` goes past the tracker. How they differ, and where `{local}` won't work, is covered in the section on the [second step](split.md#step2).
- **In a downloaded bundle, use `{local}`.** If you download the flow as a [ready-made bundle](flows.md#link), write the link to the landing page with the `{local}` macro:

    ```html
    <a href="{local}"> ... </a>
    ```

    Such a link is local: the visitor stays on your hosting, and the landing page opens from the same archive. `{next}` works in a bundle too, but takes the visitor away to the flow's domain. Write `{local}` on its own, with nothing in front: both `page.php{local}` and `/{local}` break the link.

- **Without a second step the macro is empty.** If no landing page is chosen in the way, there will be nothing in place of `{next}`, and the button will open the prelanding again instead of the landing page. Don't forget to choose the next step site or URL in the way settings.
- **One page for both cases.** So that a prelanding isn't left with a dead button in a way without a second step, wrap the link in a conditional block and give an order form as the fallback:

```html
{if-next}
<a href="{next}">Learn more</a>
{/if-next}
{not-next}
<form action="order.php" method="post">
    <input type="hidden" name="sub1" value="{click}" />
    ...
</form>
{/not-next}
```

More about such blocks in "[Conditional blocks](macros.md#blocks)".

<a id="white"></a>
## The white page

A white page needs no macros: neither `{click}` nor `{next}` should be on it. It takes no orders and leads nobody anywhere. But moderators and bots read it carefully, so something else is asked of it - to look like a finished site:

- The main page opens without errors, with its styles and pictures.
- The inner pages exist: privacy policy, terms, contacts. The links to them lead to real files of the site, not into the void.
- The links between pages are relative, `policy.html`, not `/policy.html`: the reason is explained [below](#paths).
- The page carries no traces of the offer, no foreign pixels and no links to landing pages.

A white page is chosen in the [trafficback](filter.md#trafficback) of a flow, which is what it needs the "White" type for.

<a id="macros"></a>
## Where macros work

The data is replaced after all the PHP scripts of the site have run, so it's enough to put the macro itself into the site's content, and it will be filled with the right value.

Macros are filled in on the page the tracker shows to the visitor, that is, the main one. If the visitor moves to another file inside the site, say, to the form handler or to its own thank-you page, the macros there stay plain text. The same goes for the attached `.js` and `.css` files: the tracker doesn't touch them. So pass everything they need, the click ID above all, from the form.

For the same reason macros won't be filled in if you open the site by its direct address from the list of sites: the tracker takes no part in such a view.

Besides the obligatory `{click}` and `{next}`, the rest of the macros work on a site too. Here are the ones that come in handy most often:

| Macro | What goes in | What for |
|---|---|---|
| `{geo}` | the visitor's country code | to pass the country into the order in a hidden field |
| `{flow}` | the flow identifier | to tell flows apart when one site works in several |
| `{subid}`, `{utm_source}`, `{utm_campaign}` and other tags | the tags from the ad link | to pass them to the affiliate network with the order or to [show them on the page](#params) |
| `{query}` | all the parameters of the link in one line | to append them to a link to another site |
| `{hide1}` - `{hide6}` | the hidden data of the way or flow | a [headline of its own](macros.md#headlines), a [button](macros.md#showcase) or a [pixel](macros.md#pixel) in every flow on one and the same site |

The full list with the source of every value is in "[Macros](macros.md#macros)", along with the [conditional blocks](macros.md#blocks) that show or hide whole pieces of a page, and ready-made tricks with them.

Two neighboring questions live on pages of their own. How to count views, scrolls and button clicks on a site is covered in "[Events](event.md)". How to mark a lead on the thank-you page when the network sends no postback - in "[Tracking via pixels](pixel.md)".

<a id="params"></a>
### Link values in PHP code

A macro puts the value onto the page as is, with no processing whatsoever. The tags, `{subid}`, `{data1}` and `{query}` come from the link, and a link may hold anything: a quote, an angle bracket, a piece of markup. For the hidden field with the click ID that doesn't matter, the tracker makes `{click}` and `{geo}` itself. It matters where a value from the link is visible as page text, sits in a tag attribute or lands inside a script: a stray quote will break the markup or the script.

Take such values not with a macro but in the page's PHP code, from the `$params` array, and process them yourself. The keys of the array are the macro names without the braces: `click`, `geo`, `subid`, `utm_term`, `data1`, `hide1`, `next` and the rest. The values in it are the same, unprocessed.

```php
<?php $term = htmlspecialchars( $params['utm_term'] ?? '' ); ?>
<h1>Buy <?= $term ?></h1>
<input type="text" name="comment" value="<?= $term ?>" />
<script>var term = <?= json_encode( $params['utm_term'] ?? '' ) ?>;</script>
```

This way the page gets safe text instead of a bare `{utm_term}`. The same method lets you check a value: for example, let only digits through or compare it with a list of your own.

Things to keep in mind:

- **PHP runs before the macros are replaced.** Inside PHP code `{click}` is still just a seven-character piece of text, while `$params['click']` is already the real click ID. Only the latter can be compared and checked.
- **The array is visible in the code of the page itself** and of the files it pulls in with `include` or `require`. Inside a function of your own it isn't there, and `global` won't help: pass the array or the value you need to the function as an argument.
- **An empty value is an empty string**, but the `?? ''` from the example won't hurt: with it the page gives no warning even where there's no array at all, for example, when opened by its direct address.
- **It works where the tracker runs the page itself**: on a site from the storage and with the "[Open local file](method.md#local)" method. A page the tracker fetches from another address arrives ready-made, and only macros work in it. A site from the storage has no array either if you work through the client file and that site's files aren't next to it: the file takes the page from the storage by link. To have `$params` in place, download the [bundle](flows.md#link).

<a id="paths"></a>
## Paths, anchors and the base tag

The visitor sees your site at the flow's address, while the site's files sit in the storage in a folder of their own. For the pictures, styles and scripts to be found, the tracker adds a `base` tag to the main page, pointing at that folder. There are three things you need to know about this tag.

**Relative paths work, paths from the root don't.** `img/photo.jpg` and `css/style.css` will be found in the site's folder. But the browser will look for `/img/photo.jpg` in the root of the domain, where your site isn't. If the site is left without styles and pictures after the upload, the first thing to look for in the code is paths that start with a slash - and remove that slash.

**Links like `#order` break tracking.** An ordinary "Order" button that scrolls the page to the form is written as `<a href="#order">`. With the `base` tag such a link no longer leads to a place on the current page but to the site's direct address in the storage. The page reloads from there, without the tracker, the macros on it stay plain text, and the order leaves without a click ID. There's no need to edit every link: paste a ready-made script at the very bottom of the main page, before `</body>`. It catches all the #-links at once and, instead of following them, smoothly scrolls the page to the right place:

```html
<script>
document.addEventListener('click', function (e) {
    var a = e.target.closest && e.target.closest('a[href^="#"]');
    if (!a) return;
    e.preventDefault();
    var id = a.getAttribute('href').slice(1);
    var el = id && (document.getElementById(id) || document.getElementsByName(id)[0]);
    if (el) el.scrollIntoView({ behavior: 'smooth' });
}, true);
</script>
```

The links themselves stay as they were, `<a href="#order">`, and the script finds the place to scroll to by the `id` or `name` from the link. A dummy `#` link and a link to a block that isn't on the page will simply do nothing. A scroll script of the site's own, if it has one, is no obstacle. To check, click the button and see whether the address in the browser's address bar has changed.

**The tag needs a `<head>`.** The tracker inserts `base` into the head of the page. If the main page has no `<head>` tag, there's nowhere to insert it, and the site's files won't be found. An ordinary site always has a head, but a home-made three-line page may turn out to have none.

If the `base` tag gets in the site's way, you can switch it off: add the comment `<!--nobase-->` to the code of the main page. Then all the paths to pictures, styles, scripts and the form handler have to be written as full addresses, with the storage domain and the site's folder. Do this only when you know exactly why.

<a id="server"></a>
## What the storage server can do

An archive from an affiliate network often contains PHP code: an order handler, template includes, sometimes a whole library. It runs on the storage server, and not everything that worked at the network will work for you.

On your own storage:

- **PHP version 8.4.** Short `<?` tags work. Old code written for PHP 5 or 7 may throw errors or a white screen.
- **`.htaccess` files have no effect.** Pretty addresses, redirects and bans written in them won't work. Links inside the site must lead to real files.
- **Letter case in file names matters**, as already said in the section on the [archive](#archive).

If you work on the tracker's shared storage, the administrator sets it up, and its abilities may be different: ask them.

A white screen instead of the site, when the archive is packed properly, almost always means an error in the PHP code. The easiest way is not to fix someone else's code but to keep the essentials of it: the page and the handler that sends the order to the network.

<a id="files"></a>
## File manager and editor

You can fix a pixel or a typo right in the browser, with no SFTP and no re-uploading of the archive. Click the "File manager" button next to the site in the [list](sites.md#list). In it you can:

- walk through folders,
- upload several files at once,
- create files and folders,
- delete files and folders,
- download a file, a folder or the whole site. A folder and a site are downloaded as a ZIP archive.

![The file manager of a demo landing page: folders and files with dates and sizes, buttons in each row, file upload and the fields for a new file and folder](img/sites-files.png)

What it doesn't have: renaming, moving, copying and unpacking archives. To rename a file, download it, upload it under the new name and delete the old one. A ZIP uploaded to the manager will just lie there as an archive: update a whole site with a [new archive in its settings](sites.md#add).

What to watch out for when uploading:

- **File names change.** A file uploaded or created in the manager gets a name in lowercase Latin letters: Cyrillic is transliterated, spaces become hyphens, other characters except the dot, the hyphen and the underscore disappear. `Photo 1.JPG` becomes `photo-1.jpg`, and a link to the old name in the page code stops working. Name files properly from the start or fix the links. Inside a ZIP archive uploaded as a whole the names stay as they were, but files with Cyrillic or spaces in their names are only shown by the manager: it can't open, download or delete them. Fix the names in the archive before uploading.
- **Don't take the success message at its word.** The manager may report a successful upload even when the storage hasn't accepted the file. After uploading, see whether the file has appeared in the list.

<a id="editor"></a>
### The editor

The editor opens `php`, `html`, `htm`, `css`, `js`, `txt`, `xml`, `json` and `ini` files. Pictures and other files can't be edited in the browser: you can download them, delete them and upload them again.

![The editor with the index.html of a landing page: the hidden field of the order form holds {click}, "Save" buttons above and below](img/sites-editor.png)

There are two ways to save a file:

- **The "Save" button** saves, reports the result and takes you back to the list of files.
- **`Ctrl+S`** (`Cmd+S` on a Mac) saves the file without leaving the editor and without any messages. It will keep quiet about an error, too. Handy for a series of small edits, but save the last of them with the button.

Download the file before a big edit: the editor keeps no history of changes, and there will be nowhere to get the previous version from.

Check the result after an edit - preferably through the flow link: if you open the site by its direct address from the list, the macros won't be filled in. And if the tracker says the storage cannot write to the folder, check the owner of the site folders on the storage server.

The file manager isn't the only way to get to the files. A whole site is updated with a [new archive](sites.md#add), on your own storage the files are available over SFTP, scripts can work with them [through the API](../../references/api-sites.md#manager), and small edits can be handed over to the [AI assistant](#assistant).

<a id="assistant"></a>
## Let the AI assistant prepare it

Putting a hidden field into three forms and replacing a dozen links is dull work, and you can hand it over to the [AI assistant](aibot.md). All it has is little paws, of course, but with those paws it turns out masterpieces that not every web developer could pull off! The assistant itself is an add-on module: if there's no "AI Assistant" section in the menu, your tracker doesn't have it. To work with sites it needs the same thing you do - a site storage. The assistant has no button in the "Sites" section: all requests are written in its chat.

What it does with sites on its own:

- **Reads the site's files.** It sees the list of files and opens the text ones: pages, styles, scripts. It can find which forms lack the click ID and which links lead the wrong way. Files over 64 KB it reads only in pieces, and it opens no more than three files per answer.
- **Edits text files.** It finds the right place and replaces it: in `php`, `html`, `htm`, `css`, `js`, `txt`, `json`, `xml` and `ini` files, a file of up to 1 MB and up to ten places in it at a time. For a bigger file it will write the edit in its answer, and you'll make it yourself. The [card](aibot.md#actions) shows which lines were there and what they'll become.
- **Uploads an archive as a new site.** Attach a ZIP to your message and ask it to create a site from it. The archive goes to the storage as is: the assistant sees only the list of files, not their contents, so it can't say whether there's a working site inside. The file size is up to 8 MB.
- **Builds a site from a description.** A white stand-in page, a landing page for one product or a small shop of your offers, complete with policy and terms pages.
- **Renames and deletes a site** as a whole.

The sites the assistant builds itself can be in PHP too. It writes an order handler (`order.php`) only if you give it your affiliate network's order API: it won't make one up. Without the API the form has nothing to send the order with, and the handler is yours to add. For a white page that's no obstacle, it doesn't need a handler anyway.

> [!WARNING]
> **Important!** The assistant knows about `{click}` and `{next}` itself and counts the forms without `{click}` on the main page, but that's a hint, not a guarantee. Check the result: open the card, and then the site itself through the flow link.

How to ask:

- "Look at the site "Slimming tea": do all the forms have a hidden field with the click ID? The field name is `sub1`."
- "On the site "Tea preland", replace all the links to the landing page with the `{next}` macro."
- "Replace the #-links on this site with script scrolling."
- "Build a white page about tea delivery, with a privacy policy and contacts."

Whether anything changes right away depends on the [access level](aibot.md#levels). At the "Manual" level every edit waits for your click on the card. At the "Create" level the assistant creates new sites without asking, and at the "Create and change" level it edits files the same way. A message with an attached file waits for the button at any level. A bad file edit can be rolled back: in the "[Actions](aibot.md#journal)" journal it has a "Put it back" button.

![The AI assistant's chat: the card of an edit to index.html on a landing page - the order form gets its handler and a hidden field with {click}, with the "Apply", "Cancel" and "Discuss" buttons below](img/prepare-assistant.png)

The assistant speeds the preparation up, but doesn't cancel the check. It doesn't know whether the site works: only a test order shows that.

<a id="check"></a>
## Checking before launch

The site is ready when a test order has reached the tracker. Everything before that is guesswork.

1. **Open the flow link.** Choose the site in a way of a [flow](flows.md) and follow the flow link, as a visitor would. It makes sense to keep a separate flow for checking sites: the test clicks and orders won't mix with your live statistics. Don't check by the address from the list of sites: macros are never filled in there, and you'll learn nothing. If the flow has a filter switched on, make sure it hasn't sent you yourself to the white page.
2. **Look at the page.** The styles and pictures are in place, the buttons scroll to the form and don't change the address in the browser's address bar.
3. **Open the page source.** Search it for `{click}` and `{next}`. No macros should be left: the hidden field of the form holds a click ID, not the word `{click}`, and the links to the landing page hold a real address, not `{next}`. If a macro is still there as text, go through the [list of reasons](macros.md#where).
4. **Walk the visitor's path.** On a prelanding, click every button: all of them must lead to the landing page. On a landing page, check every form.
5. **Place a test order.** Fill in the form so that the order is easy to recognize, and send it. The thank-you page must open without errors.
6. **Find the order in the tracker.** The click will show up in the [clicks log](stats.md#log), and the lead in the [leads](stats.md#leads), with the country and the tags you came with. The lead arrives by postback from the affiliate network, so the postback has to be [set up](postback.md) by then. If the click is there and the lead isn't, look into the [postbacks log](postback.md#log): it will show whether the network sent your click ID.

What such a check finds most often:

| What you see | What's wrong |
|---|---|
| A white screen, `403` or `404` | the archive is packed with a subfolder or there's no main page: "[The archive](#archive)". Or an error in the PHP code: "[What the storage server can do](#server)" |
| A site without styles and pictures | paths from the root or a different letter case in the names: "[Paths, anchors and the base tag](#paths)" |
| `{click}` is visible on the page or in the code | the site is opened by its direct address, or the macro isn't in the main page: "[Where macros work](#macros)" |
| After a click on a button the address has changed and the macros are gone | a #-link: "[Paths, anchors and the base tag](#paths)" |
| A button on the prelanding leads nowhere or opens the prelanding again | no second step is chosen in the way or the link isn't replaced with `{next}`: "[Links on a prelanding](#next)" |
| The order is in the network, the lead isn't in the tracker | the form has no field with `{click}`, the field has the wrong name or the handler doesn't pass it on: "[The click ID on a landing page](#click)" |

Everything adds up? Go ahead and run traffic.
