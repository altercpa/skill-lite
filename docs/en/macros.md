# Macros

A macro is a word in curly braces that the tracker swaps for a real value at the moment of the visit: the click ID, the visitor's country, a tag from the ad or whatever you've typed into the flow settings yourself. Write `https://example.com/land?sub1={click}&country={geo}` into the way link, and the affiliate network gets the click ID and the country of every visitor.

Macros work not only in links, but right on the pages too. One and the same landing page will show the headline from the ad, hide a button that has no business being in this way and plug in the right pixel. Here we cover the macros of flows: they work in ways, on the second step and in the trafficback. Outgoing postbacks have [a set of their own](tags.md#macros), and filter campaigns have only `{geo}`, `{geoup}` and `{ip}`, covered in [processing methods](method.md#campaign).

<a id="macros"></a>
## Automatic content replacement

The tracker automatically replaces the link text or the content of the downloaded site. Want to pass a tag from the ad on to the affiliate network or show it on the page? Put a macro where it belongs. These are at your disposal:

| Macro | What goes in | Where it comes from |
|---|---|---|
| `{click}` | click ID | issued by the tracker |
| `{flow}` | flow ID | issued by the tracker |
| `{way}` | number of the way the visitor took | issued by the tracker |
| `{site}` | number of the site from the storage chosen in the way, or `0` | way settings |
| `{user}` | your user ID | issued by the tracker |
| `{host}` | the domain on which the transition was made | visit address |
| `{geo}` | two-letter ISO code of the visit's country in lowercase letters | visitor's IP address |
| `{query}` | all the link parameters in one line | everything after `?` |
| `{next}` | full link of the second step (landing page) with the domain and flow specified | [second step](split.md#step2) of the way |
| `{local}` | second step link without the domain: the path of the current visit and `?next=...`, but in a way link only `?next=...` | second step of the way |
| `{direct}` | direct link of the second step without redirect | second step link |
| `{adid}` | advertising campaign click ID | `fbclid`, `gclid` and others, the full list is below the table |
| `{data1}` `{data2}` `{data3}` `{data4}` `{data5}` | arbitrary data | `data1` ... `data5`, and if there's no such thing, `d1` ... `d5` |
| `{subid}` | value of the `subid` tag | `subid` |
| `{customer}` | Customer tag: your own mark for a client | `customer` |
| `{utm_source}` `{utm_campaign}` `{utm_content}` `{utm_term}` `{utm_medium}` | values of the UTM Source, Campaign, Content, Term and Medium tags | parameters of the same name |
| `{esub}` | encrypted SubID tag | `subid` |
| `{eutms}` `{eutmc}` `{eutmn}` `{eutmt}` `{eutmm}` | encrypted UTM Source, Campaign, Content, Term and Medium tags | `utm_source`, `utm_campaign`, `utm_content`, `utm_term`, `utm_medium` |
| `{eutmu}` | encrypted Customer tag | `customer` |
| `{ed1}` `{ed2}` `{ed3}` `{ed4}` `{ed5}` | encrypted arbitrary data fields | `data1` ... `data5` or `d1` ... `d5` |
| `{hide1}` `{hide2}` `{hide3}` `{hide4}` `{hide5}` `{hide6}` | [hidden data](#hidden) that isn't in the link | way settings, and if empty there, the flow's |

For `{adid}`, the first non-empty parameter of this list is taken, exactly in this order: `fbclid`, `gclid`, `gbraid`, `wbraid`, `adclid`, `adsclid`, `rb_clickid`, `clid`, `ttclid`, `ttlid`, `twclid`, `msclkid`, `yclid`, `bbg`, `external_id`, `adid`, `unique_id`, `uid`.

Without a second step, the `{next}`, `{local}` and `{direct}` macros are empty. `{direct}` is also empty when the second step is a site from the storage.

If there's no value, the macro simply vanishes: the visitor came without the `utm_term` tag, and nothing at all is left where `{utm_term}` was. When an empty spot won't do, [conditional blocks](#blocks) come to the rescue.

<a id="where"></a>
## Where the replacement works

The tracker replaces macros in what it hands to the visitor itself: in the link it sends them to and in the page it shows them. What exactly gets processed depends on the [working method](method.md#available):

| Working method | Where macros are replaced |
|---|---|
| 301 and 302 redirects, meta redirect, JS redirect, IFrame | in the link |
| URL contents (curl), URL contents with no changes | in the link and in the loaded page |
| Local file | in the file path and in its contents |
| Site from the storage | in the main page of the site |

All of this works the same way in ways, on the second step and in the trafficback. There are two differences:

- **Trafficback.** A screened-out visitor has no way, so `{way}` equals `0`, and hidden data is taken from the flow.
- **Second step.** Both the landing page link and the page itself are processed, and hidden data is taken from the same way. There's no third step, so `{next}`, `{local}` and `{direct}` are empty on the landing page.

Three rules people trip over most often:

- **Macros work only on the page that the tracker itself shows.** On a site from the storage, that's the main page. On its other pages, in the form handler and in the `.js` and `.css` files a macro will simply stay a word in curly braces. Whatever is needed further on, pass it from the main page yourself: the click ID, for example, in a [hidden form field](prepare.md#click).
- **PHP first, replacement after.** The site's code runs before the tracker puts the values in, so a macro written inside PHP is still just the word `{click}` at that moment. But the values themselves are within the code's reach: a site from the storage and a local file get all of them in the [`$params` array](prepare.md#params) under the macro names - `$params['click']`, `$params['utm_source']`, `$params['hide1']`. You can compare them, check them and write them down:

    ```php
    <?php if ($params['utm_source'] == 'facebook') { ?>
    <h1><?php echo htmlspecialchars($params['utm_term']); ?></h1>
    <?php } ?>
    ```

    The array is visible in the main code of the page file. Pass the value into your own functions yourself. Pages that the tracker shows by a link have no such array. Nor does a site from the storage have it if you work through the client file and that site's files aren't next to it: the file takes the page from the storage by a link. To have `$params` there, download the [bundle](flows.md#link).

- **The value goes in as it is.** Whatever came in the tag is what you get in place of the macro, character for character. The exceptions are `{query}`, `{next}` and `{local}`: they are already put together so that they can go straight into a link. If a value needs some work first, do it in PHP through `$params`.

A macro is still sitting on the page as plain text? Run down the list:

- This isn't the page the tracker shows: an inner page of the site, a script or a stylesheet.
- There's a typo in the name. The tracker replaces only the macros from the table above, everything else in curly braces is left untouched.
- The macro is typed into a [hidden data](#hidden) field. Macros aren't replaced inside a value.
- The page is shown by a [filter campaign](method.md#campaign), not a flow: it puts nothing into the contents of pages.

<a id="blocks"></a>
## Conditional blocks

A piece of a page or of a link can be shown only when a macro has a value, or the other way round - only when it has none:

- `{if-name}...{/if-name}` - the content stays if there is a value.
- `{not-name}...{/not-name}` - stays if there is no value.

Replace `name` with the name of any macro from the table: `{if-next}`, `{not-utm_source}`. Not only a missing value counts as empty, but `0` too. Blocks work everywhere the macros themselves do.

For example, one page for two cases: in a way with a second step it shows the link onwards, and in a way without one, the order form.

```html
{if-next}
<a href="{next}">Find out more</a>
{/if-next}
{not-next}
<form action="order.php" method="post">
    <input type="hidden" name="click" value="{click}">
</form>
{/not-next}
```

Blocks of different macros can be nested in one another: `{if-next}` inside `{if-hide2}` works when both are filled in. A block inside a block of the same kind for the same macro is not supported.

A block checks only one thing: whether the value is empty or not. It can't compare a tag with a word or show a piece of the page to one country only. For that, set up separate [ways with filters](split.md#wayfilters): each will have its own page or its own [hidden data](#hidden).

<a id="adtext"></a>
### A headline from the ad tag

The ad promises "Slimming tea", and the landing page greets the visitor with generic words. Let the page repeat what the person clicked on.

1. Pass the text in the flow link, for example, in the UTM Term tag: `utm_term=Slimming+tea`. Usually the ad network's keyword macro goes there, in the "[Tags](flows.md#tags)" block of the flow.
2. In the page code, write both versions where the headline goes, with the tag and without it:

```html
{if-utm_term}<h1>{utm_term}</h1>{/if-utm_term}
{not-utm_term}<h1>Natural tea delivered to your door</h1>{/not-utm_term}
```

A visitor came with the tag - the headline shows its text. No tag - the headline is the fallback one, and there's no empty spot on the page.

UTM Term makes it into the statistics, and the headline text will end up there too. If this tag is taken for something else, pass the text in `data1` and write `{data1}`: arbitrary data plays no part in the statistics.

<a id="pass"></a>
## Passing the click and tags on

The affiliate network has to send the click ID back in the postback, otherwise the tracker won't know whose lead it is. And it's handy for you to see your own campaigns in its statistics. All of this goes in the way link:

```url
https://example.com/offer?sub1={click}&sub2={utm_campaign}&sub3={adid}
```

The parameter names `sub1`, `sub2`, `sub3` are just examples here: write the ones your network accepts. Put the click ID into the parameter that it will later send back in the [postback](postback.md).

There may be no tags at all. To avoid sending an empty parameter, wrap it in a conditional block, they work in links too:

```url
https://example.com/offer?sub1={click}{if-adid}&sub3={adid}{/if-adid}
```

Need to pass everything at once? Use `{query}`. It holds all the parameters the visitor came to the flow link with, already prepared for going into an address:

```url
https://example.com/offer?{query}
```

What can go wrong:

- **The `&` and `#` characters and spaces in a tag.** A single tag goes in as it is. An `&` or a `#` cuts the value short, and with a space the page that the tracker shows [by a link](method.md#curl) won't open. Stick to letters, digits, hyphens and underscores in tags, or pass everything through `{query}`.
- **`{query}` hands over everything without sorting it out.** That includes the `cpc` parameter, the cost per click, if you pass it to the tracker. Don't want to show the affiliate network your spend? List the tags you need one by one.
- **Only one question mark.** If the address already has a `?`, add your parameters with `&`.

On a page, macros work the same way as in a link. When a site is shown, the click ID usually goes into a hidden form field, and the link to the landing page comes from `{next}`: that's covered in [preparing a site](prepare.md#click).

<a id="encrypted"></a>
### Don't show the affiliate network your campaign names

The names of your campaigns and ads tell the affiliate network where your traffic comes from and what you run it on. If you'd rather not share that, but still need to tell visits apart, pass the tags encrypted: `{eutmc}` instead of `{utm_campaign}`, `{esub}` instead of `{subid}` and so on, as in the [table](#macros).

```url
https://example.com/offer?sub1={click}&sub2={eutmc}&sub3={esub}
```

Instead of the name the affiliate network gets a code, and the tag text itself never reaches it. It can't connect the code with the name, only compare codes with one another. The code is different on every visit.

Only your tracker can read the code. A manager writes that something's wrong with the lead with such-and-such `sub2`? Paste the code into the UTM Campaign filter in the [statistics](stats.md#clicks), [leads](stats.md#leadfind) or [clicks log](stats.md#log). The tracker decrypts it by itself and shows that very campaign. A code from `{esub}` goes into the SubID filter, one from `{eutmu}` into the "Customer" filter, the rest into the filter of their own UTM tag. If the statistics are grouped by that very tag, the search window has no field for it: choose another grouping first.

![Statistics search window: the encrypted code from the affiliate link is pasted into the UTM: campaign field](img/macros-encrypted.png)

![Search result grouped by UTM Campaign: one filter is on, the table holds only the campaign tea_es_broad with its clicks and leads](img/macros-found.png)

> [!TIP]
> **Life hack:** a code from `{ed1}` - `{ed5}` can be read too, even though arbitrary data has no filter of its own. Paste it into any of these filters and run the search: the value itself shows up in the field instead of the code. Picking out clicks or leads by such a code won't work, though.

<a id="hidden"></a>
## What to hide in hidden data

Hidden data is six fields in the flow settings and six more just like them in every way. Whatever you type into them goes in place of `{hide1}` - `{hide6}`. How to fill them in is covered in the section on [flows](flows.md#hidden), and here is what to do with them.

A tag from the ad is different for every visitor, while a hidden value is different for every way. That's where the use comes from: one site is chosen in several ways or flows and behaves its own way in each. Before you try it, remember four rules:

- **The way beats the flow.** A filled way field replaces the same field of the flow, each field separately. An empty way field covers nothing up: the flow's value applies in it. The trafficback gets the flow's values.
- **A macro inside a value won't work.** Put `https://example.com/?sub1={click}` into a field, and the visitor gets `{click}` letter for letter. Write the macro on the page next to it: `{hide2}?sub1={click}`.
- **Plain text only.** The tracker cuts out HTML tags when saving and replaces quotes with their HTML codes. On a page such quotes look as usual, but in a link and inside a script they don't. So keep the markup on the page, and put words, addresses and numbers into the field.
- **Hidden doesn't mean secret.** These values aren't in the flow link, and that's all. After a redirect the value ends up in the address of the target site, and everything inserted into a page can be seen in its source code. This is no place for passwords and keys.

![Way settings window: the site Slim Tea is chosen, hidden data 1-3 hold a headline, a showcase address and a pixel number](img/macros-way.png)

<a id="headlines"></a>
### Split-testing headlines and pictures

There's no need to breed copies of a landing page for the sake of one line. Choose the same site in two ways, give each its own headline in the "Hidden data 1" field, and put `{hide1}` in the site code where the headline goes. The tracker will sort visitors into the ways, and the [statistics by way](split.md#analysis) will show which headline pays better.

So that a way without a headline isn't left with a hole in the page, give the headline a fallback:

```html
{if-hide1}<h1>{hide1}</h1>{/if-hide1}
{not-hide1}<h1>Lose weight without dieting? Easy!</h1>{/not-hide1}
```

First field filled in - your headline is on the page, empty - the fallback one.

Pictures are tested the same way. Put all the versions into the site folder, and enter the file name into the "Hidden data 4" field of each way:

```html
<img src="img/{hide4}">
```

Make sure that a file with that name really is on the site and that the field is filled in for all the ways with this site, otherwise the visitor will see an empty frame instead of the picture. It's safer to enter a default picture into the flow field: it goes to all the ways whose own field is empty.

<a id="showcase"></a>
### A button that may not be there

Whole blocks are hidden and shown the same way: enter a showcase address and a button appears, don't enter it and there's no button, and nobody suspects a thing. Enter the showcase address into the "Hidden data 2" field, and wrap the button on the page in a conditional block:

```html
{if-hide2}
<a href="{hide2}?sub1={click}">See all offers</a>
{/if-hide2}
```

The click ID is appended on the page rather than in the field, because macros aren't replaced inside a value. If the showcase address already has a `?`, write `{hide2}&sub1={click}`.

> [!WARNING]
> **Important!** You can't remove the button in one way by leaving the field empty if the address is entered in the flow: an empty way field takes the flow's value. When the button isn't needed everywhere, leave the flow field empty and enter the address only in the ways where it should be.

<a id="pixel"></a>
### A pixel of its own in every flow

One site from the storage works in a dozen flows, while every ad account has its own browser pixel of the ad network. No need to edit the site code for each flow: enter the pixel number into the flow's "Hidden data 3" field, and put the macro in its place in the site code.

```html
{if-hide3}
<script>
// ...the standard pixel loading code...
fbq('init', '{hide3}');
fbq('track', 'PageView');
</script>
{/if-hide3}
```

The field is filled in - the pixel is plugged in with your number. The field is empty - there's no pixel code on the page at all, and no requests with an empty number go anywhere. Individual ways can be given their own pixel: enter its number into the way field, and it replaces the flow's number.

Things to bear in mind:

- Put only the number itself into the field, digits only. The value gets inside the script as it is, and a stray character will break it.
- The "Setup traffic source" button rewrites the flow's hidden data [along with the tags and postbacks](tags.md#auto). Choose the source first, then enter the pixel.
- This is the ad network's pixel in the visitor's browser. Counting leads without a postback is another story, read about it in [tracking via pixels](pixel.md).
