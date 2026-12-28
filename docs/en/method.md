# Traffic processing methods

The tracker offers several methods for working with links and files. They work the same regardless of how you use the tracker: when working with links to parked domains, when working with site storage, or when using local files. The one exception is [Open local file](#local): it needs a downloaded client file.

You pick the method right where you enter the link: in a [way](split.md#ways), on its [second step](split.md#step2) and in the [trafficback](filter.md#trafficback). Most of these methods are there in filter campaigns too, and campaigns also have [some of their own](#campaign).

<a id="available"></a>
## Available working methods

Not sure which one to pick? Start from the task:

- Send the visitor to an external link - [302 redirect](#http302).
- Show someone else's site under your own domain - [the URL contents (curl)](#curl).
- Show your own pages - [a site from the storage](#site).

If no site from the storage is selected, the link and one of the methods for displaying it are used. If a site is selected, the "Show site from storage" method is used.

![The settings window of a way: no site selected, the URL filled in and the list of working methods open, from the 302 redirect to the blank page, with showing the URL contents (curl) selected](img/method-list.png)

<a id="http302"></a>
### Redirect by URL (302 redirect)

The visitor is redirected to the specified link using the `302 Found` header. This is the standard and most common way to work with redirects. [Macros are automatically replaced](macros.md#macros) in the URL.

> [!NOTE]
> It is not recommended to use 301 and 302 redirects in combination with other methods, as some ad networks may consider different delivery methods as site hacking.

<a id="http301"></a>
### Redirect by URL and glue (301 redirect)

The visitor is redirected to the specified link using the `301 Moved Permanently` header. This kind of redirect is cached even if rotation is enabled in the flow settings. Macros are automatically replaced in the URL.

> [!NOTE]
> There is a belief that this redirect method allows you to glue your link to the target domain and the target domain will be shown in advertisements. We don't recommend believing these rumors.

<a id="redirect"></a>
### Redirect via separate page (meta redirect)

The user sees a page with a loading indicator and is redirected to the target site one second after it is displayed. In this case, the browser does not receive direct 301 or 302 redirect headers, all redirects are performed using HTML. Macros are automatically replaced in the URL.

> [!NOTE]
> This redirect option is recommended if you're combining different methods of working, such as showing content for some ways and redirecting for others. This will avoid blocking an advertising campaign, for example, in Google with "Malware" mark.

<a id="jsgo"></a>
### Redirect via script (JS redirect)

The user loads a page without content and half a second later is redirected to the target site. In this case, the browser does not receive direct 301 or 302 redirect headers, all redirects are performed using JavaScript. Macros are automatically replaced in the URL.

> [!NOTE]
> This option can be used along with meta redirect to avoid blocking for "Hacked site". But this method may sometimes not work due to ad blockers in browsers.

<a id="iframe"></a>
### Show the URL in IFrame

The user sees a page with no content, on top of which an iframe opens in full screen with the site specified by the link. Macros are automatically replaced in the URL.

> [!NOTE]
> Not all sites support iframes due to security restrictions. When working with an iframe, it is recommended to open all links in a new window by adding the `target="_blank"` attribute to them, or allow displaying all sites in frames using headers.

<a id="curl"></a>
### Show the URL contents (curl)

The script loads content by the link and shows it to the user. The `base` tag is added to the content, which replaces all paths to resources. So all resources (pictures, scripts, styles) are displayed on the site without the need to change its content. GET and POST requests are supported. Macros are automatically replaced both in the URL and the content.

If the `base` tag does get in the way on some page, add the `<!--nobase-->` comment to it: the tracker will remove the comment itself and leave the tag out. This works for [sites from the storage](#site) too.

> [!NOTE]
> There is a belief that the presence of the `base` tag in the content of the site negatively affects the approval of the site by search engines. We do not recommend listening to this nonsense. Displaying content via a link is the best way to work!

<a id="proxy"></a>
### Show the URL contents with no changes

The script loads content by the link without changing paths and shows it to the user. Macros are automatically replaced both in the URL and the content.

> [!NOTE]
> When working with this technique, you must specify absolute paths with a domain for all resources: images, scripts, styles, fonts, otherwise they will not be loaded. The `action` fields in forms must also have absolute paths.

<a id="local"></a>
### Open local file

Instead of a link, set the relative path to the file that will be loaded and displayed by the script. The file must be in PHP or HTML format. Macros are automatically replaced in the contents of the file. When using files inside folders, the `base` tag will not be added automatically, don't forget to add it manually!

How the script looks for the file:

- The path is counted from the folder the client file is in, and `..` won't take you above it. Don't write parameters after `?`: they will become part of the file name.
- If a folder is given, `index.php`, `index.html` or `index.htm` from it will open.
- If there are folders in the path, for example `promo/page`, the script first looks for `promo-page-direct.php` (then `.html` and `.htm`) next to the client file. If it's there, that's what opens.
- Neither the file nor a suitable `index` - the visitor gets a 404 error.

> [!TIP]
> **Life hack:** when working with local files, you can use the `{geo}` parameter in the link to open different files depending on the visitor's country, for example: `pages/{geo}.html`. The country code goes in as lowercase letters, and you need a file for every country visitors may come to you from, otherwise the guest will get a 404.

> [!NOTE]
> This method will only work when downloading the client file from the flow. It does not work by a link: neither through the embedded TDS nor through the site storage.

<a id="site"></a>
### Show site from storage

If you select a site in the way or trafficback settings, it will be used instead of a link. Sites are located in your local [storage](sites.md). The script will show the file `index.php`, `index.html` or `index.htm` from the site folder. Macros are automatically replaced in the contents of the file.

If you work through the client file and have [downloaded the bundle](flows.md#link), that is, the file together with the sites of the flow, the site will open straight from the folder next to it. And if the site's files aren't there, the script will fetch the page from the storage.

> [!NOTE]
> A local site can contain many files, forms, scripts, thank you pages, and any other content. Some affiliate networks provide ready-made archives for uploading to the tracker.

<a id="error"></a>
### Show error page

Instead of link content, a standard NGinx error page is shown. The specific error is chosen randomly and depends on the visitor's IP address.

> [!NOTE]
> You can ignore the random selection of the error code and set your own code. To do this, enter the HTTP error code in the URL field. The most common option is to simply type in `404`. If the flow has a network template selected and the "Automatically add click ID macro to the way links" option is on, the template is applied to this value too. A template that only appends the click ID leaves the code intact. But if a template wraps the link in an address, the code is not recognized and a random error is shown.

<a id="blank"></a>
### Show blank page

Instead of linked content, a blank page with no content is displayed. Not even standard HTML tags for empty markup are sent. The response status is always `200`.

> [!NOTE]
> It is assumed that you use this option only for trafficback and traffic filters. If you want to use this option in ways, specify something in the link, as long as there is some text.

<a id="campaign"></a>
## Filter campaign methods

In a [filter campaign](start.md), the method is set separately for the target site and for the dummy site. Redirects, IFrame, both ways of showing content and the blank page are old friends from the list above. Instead of the local file, there's the "Open file with this name" method here, and the filter can also be connected to WordPress. The method is written right into the [filter file](code.md), so download the file again after changing it.

The macros from the [general list](macros.md#macros) don't work in campaigns: the filter file puts nothing into the contents of pages and takes no notice of the `<!--nobase-->` comment. But in the fields of the target and dummy sites, whether they hold a link or a file name, you can use these with any method:

- `{geo}` - the visitor's two-letter country code in lowercase letters.
- `{geoup}` - the same code in capital letters.
- `{ip}` - the visitor's IP address.

<a id="include"></a>
### Open file with this name

The script will open a file located on the server with the PHP `include` method. In the site field, specify the name of the file if it is in the same folder as the script, or the full path to the file. You can change this name on the fly in the campaign settings, no need to download a new file.

> [!NOTE]
> Don't use the standard file names: `target.php`, `dummy.php`, `black.php`, `white.php`, `bl.php`, `wh.php`, `w.php` or `b.php` - so that an intruder can't get to your site by simple guessing. If no file name is given, `black-index.php` and `white-index.php` are used for the target and the dummy site respectively. That holds while the tracker answers: with no answer the file shows the dummy site, and if its field is empty, that means `home.html`, not `white-index.php`.

With the `{geo}` macro you can open different sites depending on the visitor's country. For example, `black-{geo}.php` will open the `black-fr.php` file on a visit from France. It's handiest with a list of allowed countries set: then it's clear which files to prepare. If the needed file isn't on the server, the visitor will see a blank page. The dummy site, though, is seen by guests from all over, so better leave its name without `{geo}`.

<a id="wordpress"></a>
### Connect to WordPress

You can embed your filter directly into your WordPress site. To install, upload the `index.php` file to the server instead of the same WordPress file. Be sure to disable caching plugins as they will interfere with the filter.

The filter checks only the main page of the domain. Inner pages open as ordinary WordPress, so put it in the root of the domain: in a subfolder the filter won't work.

> [!WARNING]
> **Important!** You cannot use WordPress on both the target and the dummy sites at the same time, you'll just have one site open. Use different working methods for the target and dummy sites. It is recommended to use WordPress on the dummy site only. Use redirect or CURL for the target site.

<a id="macros"></a>
## Automatic content replacement

The tracker automatically replaces the link text or the content of the downloaded site: put a macro like `{click}` or `{geo}` where you need it, and at the moment of the visit the real value will be sitting there. The full list of macros and the conditional blocks have a page of their own.

[All macros and conditional blocks](macros.md)
