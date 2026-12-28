# Events

You can track any small events on your sites without creating new leads and conversions for them. This is useful if, say, you want to know the bounce rate (visitors who spent less than 10 seconds on the site), or the number of visitors for whom the site opened fully and who scrolled it. Each event is attached to a click, so later you can see the number of events, their conversion and the bounce rate.

<a id="setup"></a>
## Setting up events

Events are set up in the "Statistics" and "Analytics" sections. Open either of them and click the button with two bars and the "Event settings" hint above the table.

![The "Event settings" window: five events with codes and names, pageview, scroll and click ticked](img/event-window.png)

A window with the event settings will open:

- **Active checkbox**: switches the event on.
- **Code**: the character code to use in the `ev` parameter of the request.
- **Name**: what the event is called in reports.

You can use up to five different events at once. Once the events are on, you can set up a special view of the statistics section.

<a id="stats"></a>
## Statistics by events

In the statistics section you can switch on extra columns for each event: the number of events, and the conversion and bounce rates by clicks, uniques or visits to the [second step](split.md#step2). The bounce rate (the tracker calls it "Decline rate") is simply the opposite of the conversion rate here.

The statistics of each event use the following fields:

- The number of events of this type.
- CR: the conversion rate from unique clicks to the event.
- DR: the bounce rate by unique clicks.
- CRt: the conversion rate from all clicks to the event.
- DRt: the bounce rate by all clicks.
- CRn: the conversion rate to the event among visits to the second step.
- DRn: the bounce rate by visits to the second step.

![Statistics by three sites: clicks and uniques, CRt and DRt for Page View, count and CR for Scroll, count and CRt for Click button. The site Big Win has a bounce rate of 91% against 26-28% on the others](img/event-stats.png)

<a id="send"></a>
## How do I send an event?

To create an event, send a GET request to [your flow link](flows.md#link) with the event parameters in it:

- `event` - the ID of the click the event belongs to, usually the `{click}` [macro](macros.md#macros).
- `ei` - the numeric ID of the event.
- `ev` - the character code of the event.
- `dup=1` - allow duplicates of the event for one click. Without it, a repeated event of the same type for the same click isn't counted.

You can give either the character code or the numeric ID of the event. The required fields are `event+ev` or `event+ei` respectively.

> [!NOTE]
> Use the `dup=1` parameter only if you really need to collect the same event for the same click several times. The bounce rate in the statistics may then go negative, and the hit rate will shoot past 146%.

**Example of a link that sends an event:**

```url
https://click.domain.com/a1b2c3d4e5f6?event={click}&ev=pageview
```

Replace `https://click.domain.com/a1b2c3d4e5f6` with your flow link. Not the postback link but the flow link, the very one you send traffic to. You can use the standard domain of the tracker or any [parked domain](domain.md). And it has to be the same flow the click came through: an event sent to the link of another flow won't be counted. The click also has to be stored: if it isn't in the [click log](stats.md#log) (the "[Storing clicks](filter.md#privacy)" setting of the flow or the "Don't store clicks for this way in the log" checkbox of the [way](split.md#ways)), the event won't be counted, and the request itself won't do anything else: no redirect, no new click.

> [!NOTE]
> If you plan to track events by [postback](postback.md), to count mobile app installs for example, pass the flow ID in one of the tags of the target site. For example: `subid={click}&source={flow}`. Then a single link like `http://domain/{source}?event={subid}&ev=install` will work for all your flows at once.

<a id="scenarios"></a>
## Popular scenarios

The most common use of custom events is checking teaser traffic for bots. Here we track three events: `pageview` for the time of the visit, `scroll` for scrolling the page and `click` for a click anywhere on the page. Add the code below to your sites in the [storage](sites.md). It won't work on third-party sites.

<a id="pageview"></a>
### Page view and bounce rate

To track it, create an event with the code `pageview` and switch on the conversion and bounce rates by all clicks in the statistics.

**With a request:**

```html
<script type="text/javascript">
setTimeout(() => {
  fetch(location.pathname + '?event={click}&ev=pageview', { method: 'GET', keepalive: true }).catch(() => {});
}, 10000);
</script>
```

**With an image:**

```html
<script type="text/javascript">
setTimeout(() => {
  (new Image()).src = location.pathname + '?event={click}&ev=pageview';
}, 10000);
</script>
```

<a id="scroll"></a>
### Scrolling the page

To track it, create an event with the code `scroll` and switch on the conversion by clicks or uniques and the number of events in the statistics.

**With a request:**

```html
<script type="text/javascript">
addEventListener('scroll', function f() {
  removeEventListener('scroll', f);
  fetch(location.pathname + '?event={click}&ev=scroll', { method: 'GET', keepalive: true }).catch(() => {});
}, { passive: true });
</script>
```

**With an image:**

```html
<script type="text/javascript">
addEventListener('scroll', function f() {
  removeEventListener('scroll', f);
  (new Image()).src = location.pathname + '?event={click}&ev=scroll';
}, { passive: true });
</script>
```

<a id="click"></a>
### Clicking the page

To track it, create an event with the code `click` and switch on the conversion by clicks and the number of events in the statistics.

**With a request:**

```html
<script type="text/javascript">
addEventListener('click', function f() {
  removeEventListener('click', f);
  fetch(location.pathname + '?event={click}&ev=click', { method: 'GET', keepalive: true }).catch(() => {});
}, { passive: true });
</script>
```

**With an image:**

```html
<script type="text/javascript">
addEventListener('click', function f() {
  removeEventListener('click', f);
  (new Image()).src = location.pathname + '?event={click}&ev=click';
}, { passive: true });
</script>
```
