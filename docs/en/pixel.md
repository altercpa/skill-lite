# Tracking via pixels

Conversions in the AlterCPA Lite tracker can be tracked both through [server-side postbacks](postback.md) and also through client-side pixels. This allows you to install the tracking code on regular HTML sites, such as embedding on "Thanks" pages.

<a id="works"></a>
## How does a pixel work?

When a visitor follows your tracking link, a click ID is generated. This identifier is stored in a cookie of the user's browser associated with your flow. A visit by a user with this ID to a page with a pixel will generate a conversion tied to that click. Conversions can also be sent to an ad network straight from the server, with no code on your pages: that is the job of the add-on modules [Facebook pixels](fbpix.md), [TikTok pixels](ttpix.md) and [BIGO pixels](bgpix.md), which your tracker may not have.

The cookie lives for 30 days. If "Additional headers and cookie" in the flow settings is set to "Don't send additional headers and cookies to all visitors", no cookie is set and the pixel will not work. And if clicks are not stored in [the log](stats.md#log), the pixel creates a lead only with the `uid` or `subid` parameter.

> [!WARNING]
> **Very important!** This tracking option is unsafe in terms of cheating. Anyone can find the address of your pixel by placing a test order and later drive visitors to it, get click IDs and create false conversions. It is not recommended to use this approach where high accuracy and security of tracking is required.

<a id="insert"></a>
## How is a pixel inserted?

For the pixel to work, check the "**Allow tracking via pixels**" box in the flow settings. Requests to a pixel can be made by inserting an image or via AJAX. The simplest option would be to insert a pixel image into the page code. A sample of such an insert is shown in the flow settings when the box is checked.

![Flow settings, the "Integration" block: the "Allow tracking via pixels" box is ticked, and below it is the pixel example, an image tag to embed in a page](img/pixel-integration.png)

The domain hosting the pixel must match the domain that was navigated to. In case of successful operation of the pixel, the response is given the status `200`, in case of an error - the status `418`, and if pixels are off or the flow code is wrong - `404`.

<a id="format"></a>
## General link format

A link for a pixel consists of a domain, a flow code, and a pixel format:

```url
https://domain.com/code/pixel.gif
```

Where `domain.com` is your domain, `code` is the character code of the flow, and `pixel` is the pixel type: `pixel` for lead or `success` (the same as `thanks`) for approval, format: `json`, `png` or `gif`

<a id="image"></a>
## Inserting image

Pixel for creation of new lead in GIF format:

```html
<img src="https://domain.com/abcd/pixel.gif" alt="" width="1" height="1" />
```

Pixel for creation of new lead in PNG format:

```html
<img src="https://domain.com/abcd/pixel.png" alt="" width="1" height="1" />
```

Pixel for creation of approved lead in GIF format:

```html
<img src="https://domain.com/abcd/success.gif" alt="" width="1" height="1" />
```

Pixel for creation of approved lead in PNG format:

```html
<img src="https://domain.com/abcd/success.png" alt="" width="1" height="1" />
```

<a id="js"></a>
## Requesting via JavaScript

Link to create new lead:

```url
https://domain.com/abcd/pixel.json
```

Link to create approved lead:

```url
https://domain.com/abcd/success.json
```

The responses of the script are the same as the responses of the standard [API postback requests](../../references/api-tracker.md#postback).

<a id="params"></a>
## Pixel parameters

In a pixel link, you can immediately specify additional parameters that will change its behavior. Parameters are specified after the question mark, as in a regular link:

```url
https://domain.com/abcd/pixel.gif?status=approve&goal=dep
```

Available parameters:

- `status` - lead status: `new`, `hold`, `approve`, `cancel`, `trash`. Using the `success` pixel is the same as adding `status=approve`.
- `goal` - character identifier of the [goal](goal.md).
- `uid` - unique lead ID on the advertiser's side.
- `price` - payout amount per lead.
- `currency` - three-letter ISO code of the currency in which the payment is made.
- `convert` - ISO code of the currency to convert the payout into.
- `name`, `phone`, `email`, `comment`, `geo`, `ip`, `ua`, `meta[xxx]` - lead data.
- `utm_source`, `utm_campaign`, `utm_content`, `utm_term`, `utm_medium`, `subid`, `customer`, `adid`, `data1`, `data2` - lead tags that replace those received from click.
- `way`, `site` - the numbers of the way and the site. They come in handy only if clicks are [not stored](filter.md#privacy): a stored click already has its way and site, and those are taken.
- `stn`, `sth`, `sta`, `stc`, `stt` - lists of [special statuses](postback.md#statuses).

Parameters are always passed only in a GET request. The purpose of the parameters is the same as when [sending a regular postback](../../references/api-tracker.md#postback), but not all of them are accepted.
