# moTimeline

Responsive timeline layout library for JavaScript — four layouts, zero dependencies, MIT licensed.
Works with any framework or a plain `<script>` tag.

**[Live demo & docs → mattopen.github.io/moTimeline](https://mattopen.github.io/moTimeline/)**

[![npm](https://img.shields.io/npm/v/motimeline.svg)](https://www.npmjs.com/package/motimeline)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[![Preview](images/preview1.PNG)](https://mattopen.github.io/moTimeline/)

---

## Features

- **Zero dependencies** — no jQuery, no frameworks required
- **Four layouts, one option** — `layout: 'fill'` fills the shorter column, `'rows'` alternates card and date across the spine, `'stacked'` keeps one column with a date gutter; `mirrorText` mirrors the right-hand column. See **[Layouts](#layouts)**.
- **Responsive** — two columns on desktop, single column on mobile
- **Self-correcting layout** — a `ResizeObserver` watches every item; when a card grows after the first layout (late images, web fonts, your own content), the columns are laid out again in the next frame
- **Configurable breakpoints** — control column count at xs / sm / md / lg
- **Badges & arrows** — numbered badges on the center line, directional arrows
- **Optional theme** — `theme: 'default'` gives a built-in card theme with image banners and overlapping avatars; `theme: 'gap'` gives your own cards only the spacing; without a theme cards sit flush (masonry)
- **CSS custom properties** — override colors and sizes with one line of CSS
- **Category filtering** — tag items with `categories` and call `filterByCategory()` to show/hide by category; active filter persists automatically through lazy-loaded batches
- **Dynamic items** — append, insert, or inject `<li>` elements at any time via `initNewItems()`, `addItems()`, or `insertItem()`; `prependItems()` puts newer items on top while the visible content stays where it is
- **Custom card renderer** — pass `renderCard(item, cardEl)` to inject any HTML, vanilla JS, or full React components into each card slot; the library handles everything else
- **Publisher-ready ad slots** — the most publisher-friendly timeline on npm: `adSlots` injects viewport-triggered `<li>` placeholders at configurable cadences (`every_n` or `random`), fires `onEnterViewport` exactly once per slot at ≥ 50% visibility, works seamlessly with infinite scroll, and cleans up on `destroy()`. Drop in AdSense, house ads, or any network with three lines of code.
- **Bootstrap compatible** — wrap the `<ul>` in a Bootstrap `.container`, no config needed
- **ESM · CJS · UMD** — works with any bundler or as a plain `<script>` tag

---

## Used by

| | |
|---|---|
| <img src="https://mattopen.github.io/moTimeline/used-by/exponde.svg" alt="exponde logo" width="32" height="32"> | [exponde.com](https://www.exponde.com/companies) — company and product directory |
| <img src="https://mattopen.github.io/moTimeline/used-by/mattopen.svg" alt="mattopen logo" width="32" height="32"> | [mattopen.com](https://www.mattopen.com) |

## Installation

```bash
npm install motimeline
```

### ESM

```js
import MoTimeline from 'motimeline';
import 'motimeline/dist/moTimeline.css';
```

### UMD (no bundler)

```html
<link rel="stylesheet" href="moTimeline.css">
<script src="moTimeline.umd.js"></script>
<script>
  // The UMD build sets window.MoTimeline to a namespace; the class is MoTimeline.MoTimeline
  const tl = new MoTimeline.MoTimeline('#my-timeline', { theme: true });
</script>
```

---

## Quick start

```html
<ul id="my-timeline">
  <li>
    <div class="mo-card">
      <div class="mo-card-body">
        <h3>Title</h3>
        <p class="mo-meta">Date</p>
        <p>Text…</p>
      </div>
    </div>
  </li>
  <!-- more <li> items -->
</ul>

<script type="module">
  import MoTimeline from 'motimeline';

  const tl = new MoTimeline('#my-timeline', {
    showBadge: true,
    showArrow: true,
    theme:     true,
  });
</script>
```

### With banner image and avatar (`theme: true`)

```html
<li>
  <div class="mo-card">
    <div class="mo-card-image">
      <img class="mo-banner" src="banner.jpg" alt="">
      <img class="mo-avatar" src="avatar.jpg" alt="">  <!-- optional -->
    </div>
    <div class="mo-card-body">
      <h3>Title</h3>
      <p class="mo-meta">Date</p>
      <p>Text…</p>
    </div>
  </div>
</li>
```

### Own cards with spacing only (`theme: 'gap'`)

Keep your own card styling and add the class `mo-card`; `theme: 'gap'` adds only the gap to edge and center line:

```html
<li>
  <div class="my-card mo-card">…</div>
</li>
```

```js
new MoTimeline('#my-timeline', { theme: 'gap' });
```

Give the card its own `padding` or `border` — otherwise the browser's default margins of `h3`/`p` inside add to the gap.

### Rendered DOM (after init)

The library injects classes and elements into your markup. Here is what a fully rendered item looks like:

```html
<!-- Container gets mo-timeline, mo-theme, mo-twocol added -->
<ul class="mo-timeline mo-theme mo-twocol">

  <!-- Left-column item: mo-item + js-mo-item added to every <li> -->
  <li class="mo-item js-mo-item">
    <span class="mo-arrow js-mo-arrow"></span>   <!-- injected when showArrow: true -->
    <span class="mo-badge js-mo-badge">1</span>  <!-- injected when showBadge: true -->
    <div class="mo-card">
      <div class="mo-card-image">
        <img class="mo-banner" src="banner.jpg" alt="">
        <img class="mo-avatar" src="avatar.jpg" alt="">
      </div>
      <div class="mo-card-body">
        <h3>Title</h3>
        <p class="mo-meta">Date</p>
        <p>Text…</p>
      </div>
    </div>
  </li>

  <!-- Right-column item: also gets mo-inverted + js-mo-inverted -->
  <li class="mo-item js-mo-item mo-inverted js-mo-inverted">
    ...
  </li>

</ul>
```

> `js-mo-*` classes are JS-only selector mirrors of their `mo-*` counterparts — use them in your own scripts to avoid coupling to styling class names.

---

## Options

<div style="overflow-x:auto">

| Option | Type | Default | Description |
|---|---|---|---|
| `columnCount` | object | `{xs:1, sm:2, md:2, lg:2}` | Columns at each responsive breakpoint: `xs` < 600 px · `sm` < 992 px · `md` < 1 200 px · `lg` ≥ 1 200 px. Set any key to `1` to force single-column at that width. The center line, badges, and arrows are only visible in two-column mode. |
| `layout` | string | `'fill'` | How items are placed. `'fill'` — each item goes into the shorter column, so cards pull up alongside each other and leave no gaps. `'stacked'` — a single column with the spine on the left and the date in a gutter beside it. `'rows'` — like `'stacked'`, but card and date swap sides on every item; one item per row, so nothing is pulled upward. `'stacked'` and `'rows'` read the date from `data-mo-date` (set it directly, or pass `date` to `addItems()`). |
| `mirrorText` | boolean | `false` | Right-hand cards align their text toward the center line, so the two columns read as reflections. Independent of `layout`. |
| `showBadge` | boolean | `false` | Render a circular badge on the center line for every item, numbered sequentially. Badges are automatically hidden when single-column mode is active. |
| `showArrow` | boolean | `false` | Render a triangle arrow pointing from each card toward the center line. Automatically hidden in single-column mode. |
| `theme` | string \| boolean | `false` | `'default'` (or `true`) — built-in card theme: white cards with drop shadow, image banners, overlapping circular avatars, styled badges, plus the card gap; adds `mo-theme`. `'gap'` — only the gap of each `.mo-card` (and filled ad slot) to edge and center line, no look of its own; adds `mo-gap`. `false` — no theme, cards sit flush. Both classes can also be set manually in HTML. |
| `showCounterStyle` | string | `'counter'` | `'counter'` — sequential item number (1, 2, 3…). `'image'` — image from `data-mo-icon` on the `<li>`; falls back to a built-in flat SVG dot if the attribute is absent. `'none'` — badge element is created (preserving center-line spacing) but rendered with `opacity: 0`. |
| `cardBorderRadius` | string | `'8px'` | Border radius of the themed card and its banner image top corners. Sets `--mo-card-border-radius` on the container (only when passed — otherwise the stylesheet default applies and your own CSS can override it). Any valid CSS length is accepted (e.g. `'0'`, `'16px'`, `'1rem'`). |
| `avatarSize` | string | `'50px'` | Width and height of the circular avatar image. Sets `--mo-avatar-size` on the container (only when passed). Any valid CSS length is accepted (e.g. `'40px'`, `'4rem'`). |
| `cardMargin` | string | `'0.5rem 1.25rem 0.5rem 0.5rem'` | Margin of left-column cards under `theme: 'default'` or `'gap'`. The larger right value creates space toward the center line. Sets `--mo-card-margin` on the container (only when passed). |
| `cardMarginInverted` | string | `'0.5rem 0.5rem 0.5rem 1.25rem'` | Margin of right-column (inverted) cards under `theme: 'default'` or `'gap'`. The larger left value creates space toward the center line. Sets `--mo-card-margin-inverted` on the container (only when passed). |
| `cardMarginFullWidth` | string | `'0.5rem'` | Margin of full-width cards under `theme: 'default'` or `'gap'`. Sets `--mo-card-margin-fullwidth` on the container (only when passed). |
| `randomFullWidth` | number \| boolean | `0` | `0`/`false` = off. A number `0–1` sets the probability that each item is randomly promoted to full-width during init. `true` = 33% chance. Items can also be set manually by adding the `mo-fullwidth` class to the `<li>`. |
| `animate` | string \| boolean | `false` | Animate items as they scroll into view using `IntersectionObserver`. `'fade'` — items fade in. `'slide'` — left-column items slide in from the left, right-column items from the right. `true` = `'fade'`. Disable for individual items by adding `mo-visible` manually. Control speed via `--mo-animate-duration`. |
| `renderCard` | function \| null | `null` | `(item, cardEl) => void`. When set, called for every item instead of the built-in HTML renderer. `cardEl` is the `.mo-card` div already placed inside the `<li>`. Populate it via `innerHTML` or DOM methods. The library still owns the `<li>`, column placement, spine, badge, arrow, `addItems()`, and scroll pagination. |
| `adSlots` | object \| null | `null` | Inject ad slot placeholders into the timeline and observe them. See **Ad slots** below. |
| `watchImages` | boolean | `true` | Only for browsers without `ResizeObserver`: re-run the layout when an image inside an item finishes loading. `false` there for lists whose images have a fixed height. With `ResizeObserver` (all current browsers) every height change of an item re-runs the layout and this option has no effect. See **Re-layout while images load**. |

</div>

---

## Data attributes

<div style="overflow-x:auto">

| Attribute | Element | Description |
|---|---|---|
| `data-mo-icon` | `<li>` | URL of the image shown inside the badge when `showCounterStyle: 'image'`. Accepts any web-safe format including inline SVG data URIs. Falls back to a built-in SVG icon if absent. Also set automatically by `addItems()` when an `icon` field is provided. |
| `data-categories` | `<li>` | Space-separated list of category tokens this item belongs to (e.g. `"development architecture"`). Used by `filterByCategory()`. Set automatically by `addItems()` / `insertItem()` when a `categories` field is provided. Can also be set manually in HTML. |
| `data-mo-date` | `<li>` | Short date shown in the gutter by `layout: 'stacked'` and `layout: 'rows'` (e.g. `"Oct 2025"`). Ignored by other layouts. Set automatically by `addItems()` / `insertItem()` when a `date` field is provided. |

</div>

---

## CSS classes reference

<div style="overflow-x:auto">

| Class | Applied to | Description |
|---|---|---|
| `mo-timeline` | container `<ul>` | Core layout class. Added automatically on init; safe to add in HTML before init. |
| `mo-early` · `mo-ready` | container | `mo-early` (set in HTML) shows the columns before the script from `--mo-twocol-min`; `init()` adds `mo-ready`, which ends that rule. See [Columns before the script](#columns-before-the-script). |
| `mo-twocol` | container | Present when two-column mode is active. Triggers the center vertical line and badge/arrow positioning. |
| `mo-theme` | container | Activates the built-in card theme, including the card gap. Added by `theme: 'default'` (or `true`) or set manually. |
| `mo-gap` | container | Gives every `.mo-card` and filled ad slot the gap to edge and center line, nothing else; in one column (fill on small screens, stacked) the full-width gap on both sides, adding up between items. Added by `theme: 'gap'` or set manually. |
| `mo-item` | `<li>` | Applied to every timeline item. Controls 50 % width and float direction. |
| `mo-inverted` | `<li>` | Added to right-column items. Flips float, badge, arrow, and avatar positions. |
| `mo-offset` | `<li>` | Added when a badge would overlap the previous badge — nudges badge and arrow down to avoid collision. |
| `mo-badge` | `<span>` | Badge circle on the center line. Style via CSS custom properties. |
| `mo-badge-icon` | `<img>` inside badge | Image inside the badge when `showCounterStyle: 'image'`. |
| `mo-arrow` | `<span>` | Triangle arrow pointing from the card toward the center line. |
| `mo-card` | `<div>` | Card wrapper. Margins under `mo-theme` or `mo-gap`; shadow and border-radius under `mo-theme`. Add it to your own card element (e.g. `<div class="my-card mo-card">`) to give it the gap. The card needs its own padding or border — otherwise the browser's default margins of `h3`/`p` add to the gap. |
| `mo-card-image` | `<div>` | Optional image container inside a card. Required for the avatar-over-banner overlap. |
| `mo-banner` | `<img>` | Full-width banner image at the top of a themed card. |
| `mo-avatar` | `<img>` | Circular avatar overlapping the bottom of the banner. Always positioned on the right side of the card. |
| `mo-card-body` | `<div>` | Text content area. Padding and typography when `mo-theme` is active. |
| `mo-meta` | `<p>` | Date / subtitle line inside a card body. Muted colour, smaller font. |
| `js-mo-item` · `js-mo-inverted` | `<li>` | JS-only selector mirrors of `mo-item` / `mo-inverted`. Use in your own JS queries to avoid coupling to styling class names. |
| `mo-ad-slot` | `<li>` | Ad slot injected by `adSlots`. Takes part in column placement like an item, but is never counted as one. |
| `mo-ad-filled` | `<li>` | Ad slot filled from `adSlots.ads`. Gets the card gap via `--mo-ad-margin`. |
| `mo-ad-label` · `mo-ad-link` · `mo-ad-image` | inside a filled slot | Label text (`--mo-ad-label-color`), link (new tab, `rel="noopener sponsored"`), image. |
| `mo-filtered-out` | `<li>` | Added by `filterByCategory()` to items that do not match the active filter. Sets `display: none` and excludes the item from column-placement calculations. Removed when the filter is cleared or the item's category is selected. |

</div>

---

## API

```js
const tl = new MoTimeline(elementOrSelector, options);

tl.refresh();                      // re-layout all items (called automatically on resize and when an item changes its height)
tl.initNewItems();                 // pick up <li> elements you added yourself (above the first item: like prependItems)
tl.addItems(items);                // create and append <li> from an array of item objects (or JSON string)
tl.prependItems(items, { keepScroll }); // insert above the first item; the visible content stays put
tl.insertItem(item, index);        // insert a single item at a specific index (or random if omitted)
tl.filterByCategory(category);    // show only items matching category; null / 'all' shows everything
tl.clear();                        // remove all items and ad slots, reset counters — instance stays alive
tl.destroy();                      // remove listeners and reset DOM classes
```

### insertItem

```js
// Insert at a specific 0-based index:
tl.insertItem({ title: 'Breaking news', meta: 'Now', text: '...' }, 2);

// Insert at a random position (omit the index):
tl.insertItem({ title: 'Surprise!', meta: 'Now', text: '...' });

// Insert as a full-width item:
tl.insertItem({ title: 'Featured', meta: 'Now', text: '...', fullWidth: true }, 0);
```

Badge numbers are automatically re-sequenced after insertion. Returns the inserted `<li>` element.

### prependItems

```js
// Newer items on top, in the given order (item objects, a JSON string or <li> elements):
tl.prependItems([{ title: 'Newest', meta: 'Now', text: '...' }, { title: 'Newer', meta: '1 min ago' }]);

// Without the scroll hold — the content below moves down by the height of the new items:
tl.prependItems(items, { keepScroll: false });
```

Returns the inserted `<li>` elements. See [Loading newer items at the top](#loading-newer-items-at-the-top).

### addItems — item schema

```js
tl.addItems([
  {
    title:  "Project kickoff",         // <h3> heading
    meta:   "January 2024",            // date / subtitle line
    text:   "Kicked off the roadmap.", // body paragraph
    banner: "images/banner.jpg",       // img.mo-banner (optional)
    avatar: "images/avatar.jpg",       // img.mo-avatar (optional)
    icon:       "images/icon.svg",        // data-mo-icon on <li>, used by showCounterStyle:'image'
    categories: ["development", "architecture"] // used by filterByCategory() — array or space-separated string
  },
]);

// A JSON string is also accepted:
tl.addItems('[{"title":"From JSON","meta":"Today","text":"Parsed automatically."}]');
```

---

## React

moTimeline manipulates the DOM directly, so use a `useRef` + `useEffect` wrapper to bridge it with React's rendering. Save the snippet below as `Timeline.jsx`:

```jsx
import { useEffect, useRef } from 'react';
import MoTimeline from 'motimeline';
import 'motimeline/dist/moTimeline.css';

/**
 * items shape: [{ id, title, meta, text, banner, avatar, icon }]
 * All item fields are optional except a stable `id` for React keys.
 */
export default function Timeline({ items = [], options = {} }) {
  const ulRef  = useRef(null);
  const tlRef  = useRef(null);
  const lenRef = useRef(0);

  // Initialise once on mount
  useEffect(() => {
    tlRef.current = new MoTimeline(ulRef.current, options);
    lenRef.current = items.length;
    return () => tlRef.current?.destroy();
  }, []); // eslint-disable-line react-hooks/exhaustive-deps

  // When items array grows, pick up the new <li> elements React just rendered
  useEffect(() => {
    if (!tlRef.current) return;
    if (items.length > lenRef.current) {
      tlRef.current.initNewItems();
    } else {
      // Items removed or reordered — full reinit
      tlRef.current.destroy();
      tlRef.current = new MoTimeline(ulRef.current, options);
    }
    lenRef.current = items.length;
  }, [items]); // eslint-disable-line react-hooks/exhaustive-deps

  return (
    <ul ref={ulRef}>
      {items.map((item) => (
        <li key={item.id} {...(item.icon && { 'data-mo-icon': item.icon })}>
          <div className="mo-card">
            {item.banner && (
              <div className="mo-card-image">
                <img className="mo-banner" src={item.banner} alt="" />
                {item.avatar && <img className="mo-avatar" src={item.avatar} alt="" />}
              </div>
            )}
            <div className="mo-card-body">
              {item.title && <h3>{item.title}</h3>}
              {item.meta  && <p className="mo-meta">{item.meta}</p>}
              {item.text  && <p>{item.text}</p>}
            </div>
          </div>
        </li>
      ))}
    </ul>
  );
}
```

### Usage

```jsx
import { useState } from 'react';
import Timeline from './Timeline';

export default function App() {
  const [items, setItems] = useState([
    { id: '1', title: 'Project kickoff', meta: 'Jan 2024', text: 'Team aligned on goals.' },
    { id: '2', title: 'Design system',   meta: 'Feb 2024', text: 'Component library shipped.',
      banner: 'banner.jpg', avatar: 'avatar.jpg' },
  ]);

  const addItem = () =>
    setItems(prev => [...prev, {
      id:    String(Date.now()),
      title: 'New event',
      meta:  'Just now',
      text:  'Added dynamically from React state.',
    }]);

  return (
    <>
      <Timeline
        items={items}
        options={{ showBadge: true, showArrow: true, theme: true }}
      />
      <button onClick={addItem}>Add item</button>
    </>
  );
}
```

> **How it works:** React renders the `<li>` elements. moTimeline initialises once on mount and reads the DOM. When the `items` array grows, `initNewItems()` picks up the new `<li>` nodes React just appended. When items are removed or reordered React re-renders the list and the instance is fully reinitialised.

---

## Layouts

`layout` decides where items are placed. All four looks below use the same items and
the same options — only this one value changes.

```js
new MoTimeline('#my-timeline', { layout: 'rows', theme: true, showBadge: true });
```

<div style="overflow-x:auto">

| Value | Placement | Spine | Date gutter |
|---|---|---|---|
| `'fill'` *(default)* | each item goes into the **shorter** column, so cards pull up next to each other | centre | — |
| `'stacked'` | one column, every card on the same side | left | yes, left of the spine |
| `'rows'` | one item per row; card **and** date swap sides with every item | centre | yes, opposite the card |

</div>

**When to use which.** `'fill'` wastes no vertical space and is the right default for
cards of uneven height. `'rows'` is the classic alternating timeline: it keeps strict
document order, so item *n+1* always begins below item *n* — at the price of gaps when
one card is much taller than its neighbour. `'stacked'` reads like a changelog and is the
most compact on narrow screens.

**Dates.** `'stacked'` and `'rows'` show a date beside the spine, read from
`data-mo-date` on the `<li>`. With `addItems()` pass a `date` field:

```js
tl.addItems([
  { title: 'v1.5 shipped', date: 'Oct 2025', meta: 'October 2025', text: '…' },
]);
```

The other layouts ignore it, so the field is safe to always include.

### `mirrorText`

Independent of `layout`: right-hand cards align their text toward the centre line, so the
two columns read as mirror images instead of both being left-aligned.

```js
new MoTimeline('#my-timeline', { mirrorText: true });
```

Try all four in the **Timestamp** and **On This Day** tabs of the
[live demo](https://mattopen.github.io/moTimeline/#demo).

---

## Ad slots

Inject ad placeholder `<li>` elements at configurable positions, observe them with `IntersectionObserver`, and fire a callback exactly once when each slot reaches 50% visibility. The library owns the slot element — you own what goes inside it.

```js
const tl = new MoTimeline('#my-timeline', {
  adSlots: {
    mode:     'every_n', // 'every_n' | 'random'
    interval: 10,        // every_n: inject after every N real items
                         // random:  inject once at a random position per N-item page
    style:    'card',    // 'card' | 'fullwidth'
    onEnterViewport: (slotEl, position) => {
      // slotEl   = the <li class="mo-item mo-ad-slot"> element
      // position = its 0-based index in the container at injection time
      const ins = document.createElement('ins');
      ins.className        = 'adsbygoogle';
      ins.style.display    = 'block';
      ins.dataset.adClient = 'ca-pub-XXXXXXXXXXXXXXXX';
      ins.dataset.adSlot   = '1234567890';
      ins.dataset.adFormat = 'auto';
      slotEl.appendChild(ins);
      (window.adsbygoogle = window.adsbygoogle || []).push({});
    },
  },
});
```

### `adSlots` option shape

<div style="overflow-x:auto">

| Property | Type | Description |
|---|---|---|
| `mode` | `'every_n' \| 'random'` | `'every_n'` — inject after every `interval` real items. `'random'` — inject one slot at a random position within each `interval`-item page. |
| `interval` | number | Cadence for slot injection (see `mode`). |
| `style` | `'card' \| 'fullwidth'` | `'card'` — slot sits in the normal left/right column flow. `'fullwidth'` — slot spans both columns (adds `mo-fullwidth`). |
| `onEnterViewport` | `(slotEl: HTMLElement, position: number) => void` | Called once per slot when ≥ 50% of it enters the viewport. `position` is the 0-based child index of the slot in the container at injection time. |
| `ads` | `Array<{ id, image, alt, url, weight, label, style }>` | Optional. An ads list — the library renders one entry into each slot itself (see below). Without it, slots stay empty for `onEnterViewport`. |
| `onAdView` | `(ad: object, slotEl: HTMLElement) => void` | With `ads`: called once per filled slot when ≥ 50% of it is visible. `ad` is your own entry. |
| `onAdClick` | `(ad: object, slotEl: HTMLElement) => void` | With `ads`: called on every click on the ad link. |

</div>

### Ads list (`ads`)

Pass a list and moTimeline fills every slot with one entry, picked at random by `weight`:

```js
new MoTimeline('#my-timeline', {
  adSlots: {
    mode: 'every_n', interval: 5, style: 'card',
    ads: [
      { id: 'spring', image: '/ads/spring.png', alt: 'Spring sale', url: 'https://example.com/spring', weight: 1, label: 'Ad' },
      { id: 'shop',   image: '/ads/shop.png',   alt: 'New shop',    url: 'https://example.com/shop',   weight: 3, label: 'Ad' },
      { id: 'launch', image: '/ads/launch-wide.png', alt: 'Big launch', url: 'https://example.com/launch', weight: 2, label: 'Ad',
        style: 'fullwidth' }, // this ad's slot spans both columns
    ],
    onAdView:  (ad, slotEl) => track('view', ad.id),
    onAdClick: (ad, slotEl) => track('click', ad.id),
  },
});
```

| Field | Description |
|---|---|
| `id` | Your identifier; moTimeline does not read it. |
| `image` | Image URL, rendered as `<img class="mo-ad-image">`. |
| `alt` | Alt text of the image (also the link text if there is no image). |
| `url` | Target of the link. Only `http:` / `https:` URLs become a link — anything else (e.g. `javascript:`) shows the image without a link. |
| `weight` | Relative chance per slot; missing = `1`, `0` or not a number = never shown. Weights `1 / 1 / 8` show the third ad in about 80% of the slots. |
| `label` | Visible marking above the ad, e.g. `'Ad'` or `'Anzeige'` (`<span class="mo-ad-label">`). |
| `style` | Optional width of the slot that shows this ad: `'card'` or `'fullwidth'`. Missing or any other value = `adSlots.style`. Lets card and full-width ads run in the same list; the cadence (`mode`, `interval`) stays per list. moTimeline sets no aspect ratio: the image fills the slot width and keeps its own proportions, so you choose image format and `style` per ad. |

- The link **always** opens in a new tab with `target="_blank" rel="noopener sponsored"`; these are set by moTimeline, not taken from the entry.
- Entries are data, not HTML: everything is created with DOM APIs and `textContent`, so markup in any field is shown as text.
- A filled slot gets the class `mo-ad-filled`. The label colour follows `--mo-ad-label-color`.
- With `theme: 'default'` / `true` or `theme: 'gap'` a filled slot keeps the same gap to the edge and the spine as a card (it follows `cardMargin`, `cardMarginInverted`, `cardMarginFullWidth`). Override it with `--mo-ad-margin`, `--mo-ad-margin-inverted` and `--mo-ad-margin-fullwidth`; without a theme the gap is `--mo-ad-margin` (default `0`). Empty slots for `onEnterViewport` stay untouched — style your own content there.
- Slots are filled when they are injected, so the layout knows their height; when an image loads and the slot grows, the layout re-runs.
- Scheduling, language, targeting and counting views or clicks stay with you — pass only the ads that should run, and count in the callbacks.
- `onEnterViewport` keeps working alongside `ads`, e.g. for an ad network in the same slots.

**What the library provides:**
- A `<li class="mo-item mo-ad-slot">` element with `min-height: 100px` (so the observer can detect it before content loads). `mo-item` carries the column layout; `js-mo-item` is intentionally absent so slots are never counted as real items.
- `fullwidth` layout via the existing `mo-fullwidth` mechanism when `style: 'fullwidth'`
- Exactly-once `IntersectionObserver` (threshold 0.5) per slot
- Automatic slot cleanup on `tl.destroy()`

**What you provide:** everything inside the slot — the ad creative, network scripts, markup — or an ads list via `ads` (see above).

Slots are injected after each `addItems()` call, so they work seamlessly with infinite scroll.

## Category filter recipe

Tag items with `categories` (array or space-separated string) and wire `filterByCategory()` to your own filter buttons. The active filter is stored on the instance — items added later via `addItems()` are filtered automatically, making it fully compatible with infinite scroll.

```js
const tl = new MoTimeline('#my-timeline', { theme: true, showBadge: true });

// Load items with categories
tl.addItems([
  { title: 'API cleanup',   meta: 'Jan 2025', text: '...', categories: ['development', 'architecture'] },
  { title: 'Sprint review', meta: 'Feb 2025', text: '...', categories: 'management' },
]);

// Wire filter buttons
document.querySelectorAll('.filters button').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.filters button').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    tl.filterByCategory(btn.dataset.cat); // pass null or 'all' to show everything
  });
});

// Active filter persists through lazy-loaded batches
tl.addItems(moreItemsFromServer); // auto-filtered to match current selection
```

Or set `data-categories` directly in HTML and use `initNewItems()`:

```html
<li data-categories="development architecture">...</li>
<li data-categories="management">...</li>
```

---

## Infinite scroll recipe

moTimeline handles the layout — you own the data fetching. Wire an `IntersectionObserver` to a sentinel element below the list and call `addItems()` when it comes into view.

```html
<!-- Place a sentinel element right after the <ul> -->
<ul id="my-timeline"></ul>
<div id="sentinel"></div>
```

```js
const tl       = new MoTimeline('#my-timeline', { theme: true, showBadge: true });
const sentinel  = document.getElementById('sentinel');
let   loading   = false;
let   page      = 1;
let   exhausted = false;

const observer = new IntersectionObserver(async (entries) => {
  if (!entries[0].isIntersecting || loading || exhausted) return;

  loading = true;
  const items = await fetchPage(page); // your own async data fetch

  if (items.length === 0) {
    exhausted = true;
    observer.disconnect();
  } else {
    tl.addItems(items);                // moTimeline creates <li> and lays out
    page++;
  }
  loading = false;
});

observer.observe(sentinel);

// Example fetch — replace with your real API call
async function fetchPage(page) {
  const res  = await fetch(`/api/events?page=${page}`);
  const data = await res.json();
  return data.items; // [{ title, meta, text, banner, avatar }, …]
}
```

> `IntersectionObserver` is supported in all modern browsers with no polyfill needed. The `loading` flag prevents duplicate requests if the sentinel stays visible while a fetch is in flight. Set `exhausted = true` and disconnect when your API returns an empty page.

## Loading newer items at the top

For feeds that receive newer entries (polling, a "3 new posts" button, a websocket), call `prependItems()`. The items go above the current first item and the page does not jump: whatever the reader looks at stays at the same spot on screen.

```js
const tl = new MoTimeline('#my-timeline', { theme: true, showBadge: true, adSlots: { mode: 'every_n', interval: 5 } });
tl.addItems(await fetchPage(1));

async function loadNewer() {
  const items = await fetchNewer(); // newest first
  tl.prependItems(items);
}
```

- **Scroll position** — before the insert the library notes the first item that reaches into the view, after the insert it scrolls by exactly the distance that item moved. It finds the scrolling element itself: the nearest ancestor with `overflow-y: auto | scroll`, otherwise the window. Images in the new items that load later are compensated too, until the last one has loaded. Scrolling by the reader during that time is respected. While a hold runs, native scroll anchoring (`overflow-anchor`) is switched off on that element and restored afterwards. Give images `width` and `height` anyway — that avoids any reflow.
- **Layout** — the items that were there keep their side. The block underneath a prepended block starts level below both columns (class `mo-prepend-start`, `clear: both`); in the shorter column a gap can appear at that boundary.
- **Ad slots** — the cadence continues upward: with `every_n` there are `interval` items between two slots across the boundary as well; with `random` each block of `interval` items gets one slot once it is complete. Existing slots stay where they are. `onEnterViewport` fires once per slot as before; its `position` is the slot's child index when it was injected.
- **Badges** are numbered 1 … n from the top again. An active category filter applies to the new items.
- **Your own markup** — `<li>` elements you place above the first item and pick up with `initNewItems()` get the same treatment, scroll hold included.

### Loading newer items when the reader scrolls up

The library never loads by itself — your page decides when. Put a marker above the list and watch it with an `IntersectionObserver`; it also fires when the reader hits the very top, where no `scroll` event comes (so do not rely on `scrollTop === 0`). Arm it only after the marker has left the view once, so the first page view does not load anything.

```html
<div id="newer-sentinel"></div>
<ul id="my-timeline"></ul>
```

```js
const sentinel = document.getElementById('newer-sentinel');
let armed = false, loading = false;

new IntersectionObserver(async (entries) => {
  if (!entries[0].isIntersecting) { armed = true; return; }
  if (!armed || loading) return;
  loading = true;
  armed = false;                       // the hold scrolls the marker out of view; it re-arms then
  const items = await fetchNewer();    // your own call, newest first
  if (items.length) tl.prependItems(items);
  loading = false;
}, { rootMargin: '200px 0px 0px 0px' }).observe(sentinel);   // start 200 px before the top
```

The view stays where it is after each load, also at the very top: the new items sit above, and the reader scrolls up to them.

---

## CSS custom properties

The `--mo-card-*` and `--mo-avatar-size` values below are the stylesheet defaults. `init()` writes one inline on the container only when you pass the matching option, so your own CSS keeps working otherwise.

```css
#my-timeline {
  --mo-line-color:      #dde1e7;
  --mo-badge-bg:        #4f46e5;
  --mo-badge-color:     #fff;
  --mo-badge-size:      26px;
  --mo-badge-font-size: 12px;
  --mo-arrow-color:     #dde1e7;
  --mo-card-border-radius: 8px;
  --mo-avatar-size:          50px;
  --mo-card-margin:            0.5rem 1.25rem 0.5rem 0.5rem;
  --mo-card-margin-inverted:   0.5rem 0.5rem 0.5rem 1.25rem;
  --mo-card-margin-fullwidth:  0.5rem;
  --mo-animate-duration:       0.5s;
  /* two columns from this width of the list, before and after the script — not set by default */
  --mo-twocol-min:             600px;
  /* ads list — default: the card margins above */
  --mo-ad-margin:              0.5rem 1.25rem 0.5rem 0.5rem;
  --mo-ad-margin-inverted:     0.5rem 0.5rem 0.5rem 1.25rem;
  --mo-ad-margin-fullwidth:    0.5rem;
  --mo-ad-label-color:         #94a3b8;
}
```

---

## Columns before the script

Without the script the `<li>` items are plain full-width list items; once the script runs they snap into two columns. When
the script loads late (end of the page, deferred, a slow network) the page visibly jumps. Write the classes and a threshold
into the HTML and the items stand in their columns from the first paint:

```html
<ul id="my-timeline" class="mo-timeline mo-early mo-gap">
  <li><div class="my-card mo-card">…</div></li>
  …
</ul>
```

```css
#my-timeline { --mo-twocol-min: 600px; }
```

- `mo-early` turns the rule on; it ends as soon as `init()` adds `mo-ready`. Without `mo-early` nothing changes.
- `--mo-twocol-min` (px) is the width of the **list** from which it shows two columns — not the window. The same variable
  switches the script: with it set, the column count follows the list's width (`clientWidth >= --mo-twocol-min`) and
  `columnCount` is not used. A width change of the list alone (a side panel opening) switches the columns, too.
- `mo-gap` only when you use `theme: 'gap'`; before the script the gap is padding of the `<li>`, so cards have the width
  they get afterwards.
- Before the script, items alternate between the columns in document order; `fill` then moves an item into the shorter
  column. The width does not change, but a card can change sides.
- Layouts `rows` and `stacked` and full-width items are not covered.

Example: [`example/no-jump/`](example/no-jump/) loads the script after 2 s (`?delay=<ms>`).

---

## Re-layout while images load

An item can grow after the first layout: an image loads, a web font replaces the fallback font (`font-display: swap`), the page changes the card's content. Since v2.21.0 every item is watched by a `ResizeObserver`, and any change of its height lays the list out again — whatever the cause. Moving an item to the other column does not change its height, so a pass does not trigger the next one. The passes are throttled to one per frame (`requestAnimationFrame`):

- the first change is laid out in the next frame,
- changes arriving while a pass is booked add nothing, the booked pass sees their heights,
- the last change is always followed by exactly one more pass.

Window resizes, ad slots that change their height and a change of the list's width (`--mo-twocol-min`) take the same path. A tab in the background runs no frames; its list is laid out as soon as it is shown.

**Without `ResizeObserver`** the library falls back to a `load` listener on every image that is not complete yet; fonts and other changes are then not seen. **`watchImages: false`** turns that listener off. Use it when every image has a fixed height — CSS `height` or `aspect-ratio`, or `width`/`height` attributes on the `<img>` — so a loading image cannot change the height of its item. The list is then laid out once at start (text heights included) and again only on resize, ad slots or `addItems()`. With images of unknown height it would leave items in the wrong column.

```js
new MoTimeline('#my-timeline', { theme: 'gap', watchImages: false });
```

Example: [`example/images-throttled/`](example/images-throttled/) — forty cards with images of four heights and a log of the layout passes; throttle the network in DevTools to watch them, `?watchImages=false` to compare.

## Bootstrap integration

No framework option needed. Wrap the `<ul>` inside a Bootstrap `.container`:

```html
<div class="container">
  <ul id="my-timeline">…</ul>
</div>
```

---

## Examples

<div style="overflow-x:auto">

| Folder | Description |
|---|---|
| [`example/`](example/) | Main example — run with `npm run dev` |
| [`example/mattopen/`](example/mattopen/) | Bootstrap 5 integration |
| [`example/livestamp/`](example/livestamp/) | Livestamp.js + Moment.js relative timestamps |
| [`example/column-rounding/`](example/column-rounding/) | Column choice with fractional heights (v2.18.1 fix) |
| [`example/no-jump/`](example/no-jump/) | Columns before the script, script loaded late (v2.19.0) |
| [`example/images-throttled/`](example/images-throttled/) | Re-layout while images load, pass counter (v2.20.0; since v2.21.0 via `ResizeObserver`) |

</div>

---

## Changelog

### v2.21.0
- Fix: **items left in the wrong column when they grew after the layout.** The layout only ran again on image `load`, window resize, ad slots and list width. A web font that replaced the fallback font after the first pass (`font-display: swap`, slow connection) made cards taller without any of these events, leaving gaps of several hundred pixels in long lists. Every item is now watched by a `ResizeObserver`; a change of its height re-runs the layout (one pass per frame). Added and inserted items are observed, removed ones dropped, `clear()` and `destroy()` disconnect.
- Change: **`watchImages`** only applies without `ResizeObserver`, where the image `load` listener remains the fallback. With it, images are covered by the observer, including `watchImages: false`.

### v2.20.0
- Change: **re-layout throttled per frame instead of debounced.** A late image, a window resize, an ad slot or a width change of the list now lays out in the next frame (`requestAnimationFrame`), at most once per frame, and the last event is always followed by one pass. Before, every event pushed the pass back by 100 ms, so images arriving in quick succession left gaps until the last one had loaded. Final layouts are unchanged.
- Add: **`watchImages`** option (default `true`). `false` stops images from triggering a re-layout, for lists whose images have a fixed height. See **Re-layout while images load**; example [`example/images-throttled/`](example/images-throttled/).

### v2.19.0
- Add: **columns before the script** — `mo-early` on the list plus `--mo-twocol-min` in CSS put the items into one or two columns from the first paint, so a late script no longer makes the page jump. With `--mo-twocol-min` set, the script counts columns by the list's own width and watches it with a `ResizeObserver`. Without both, nothing changes. See **Columns before the script**; example [`example/no-jump/`](example/no-jump/).

### v2.18.1
- Fix: **`fill` could put an item in the wrong column.** Column heights were the sum of `offsetHeight`, rounded to whole pixels per item, while the browser places the floats by the fractional heights. When both columns differed by less than the accumulated rounding, an item got the class of the taller column; as a right float it then dropped into the free left column with the mirrored card margins (shifted by 12 px with `theme: 'gap'`) and left a gap beside it. `_layout()` now reads each column's real bottom edge. Example: [`example/column-rounding/`](example/column-rounding/).
- Docs: **Used by** section in the README and on the demo page (exponde.com, mattopen.com).

### v2.18.0
- Add: **`prependItems(items, { keepScroll })`** — inserts items above the first one while the visible content stays where it is, also while images in the new items are still loading. Items already there keep their side in `fill` and `rows`; the ad slot cadence continues upward; badges are renumbered. `<li>` elements placed above the first item and picked up with `initNewItems()` get the same treatment. See **Loading newer items at the top**.
- Fix: **`addItems()` with ad slots set up an item a second time.** From the second batch on, `_initItems()` took the last N children, which after an injected slot included an item already set up — it got a second badge and arrow and was counted twice for the ad cadence (slots after items 5, 10, 14, 19 instead of 5, 10, 15, 20 with `interval: 5`; badges skipped numbers). The library now marks the children it has set up and picks up exactly the others.
- Demo: the **moTimeline** tab gained a **Prepend 3 at top** button and a marker above the list that loads newer items when you scroll back up to it.

### v2.17.1
- Fix: **`theme: 'gap'` in one column** (fill below the breakpoint, and stacked) — cards now keep 16 px between each other like at ad slots (their margins no longer collapse) and the same gap on both sides (`cardMarginFullWidth`), since there is no center line. Filled ad slots use `--mo-ad-margin-fullwidth` there. `theme: 'default'` / `true` are unchanged.

### v2.17.0
- Add: **`theme` takes a name** — `'default'` (or `true`, unchanged) is the built-in theme with card gap; `'gap'` gives `.mo-card` and filled ad slots only the gap, without any look (class `mo-gap`). Own cards opt in by also carrying the class `mo-card`. `false` stays the default: cards sit flush.
- Fix: `init()` writes `--mo-card-border-radius`, `--mo-avatar-size` and `--mo-card-margin*` inline only when the option is passed, so a page's own CSS for these variables is no longer overridden.
- Demo: the **Bootstrap** tab uses own panels with `mo-card` and `theme: 'gap'`, with a toggle and an ad slot; the guide shows the theme names and the markup for own cards.

### v2.16.0
- Add: **width per ad** — an entry in `adSlots.ads` can carry `style: 'card' | 'fullwidth'`; the slot that shows it takes that width, so card and full-width ads run in the same list. Without `style` on the entry, `adSlots.style` applies as before.
- Demo: the ads list in the **Ad Slots** tab gained a full-width ad (weights 1 / 1 / 4 / 4).

### v2.15.0
- Add: **`adSlots.ads` — an ads list, rendered by the library.** Pass `{ id, image, alt, url, weight, label }` entries and each slot is filled with one of them, picked by weight. Links always open in a new tab with `rel="noopener sponsored"`; only `http(s)` URLs become links, and entries are rendered as data, never as HTML. New callbacks `onAdView(ad, slotEl)` (once per slot at ≥ 50% visibility) and `onAdClick(ad, slotEl)`. Filled slots keep the card gap to edge and spine; override with `--mo-ad-margin`, `--mo-ad-margin-inverted`, `--mo-ad-margin-fullwidth`. Without `ads`, ad slots behave exactly as before.
- Demo: the **Ad Slots** tab gained a **Source** switch (callback / ads list) with three ads weighted 1 / 1 / 8 and live view and click counts. The docs page has a new **Ad slots recipe** section; the `adSlots` options row now links there.

### v2.14.4
- Fix: **column placement went wrong once an ad slot was filled.** `refresh()` assigns columns from the heights it sees at that moment, but `onEnterViewport` fills a slot later — if the ad is taller than the empty slot, items further down sat in the wrong column. Every ad slot is now watched by a `ResizeObserver`, and any change in its size re-runs the (debounced) layout, including ads that load asynchronously such as AdSense.

### v2.14.3
- Fix: **ad slots stayed invisible with `animate`.** Slots carry `mo-item`, so `animate: 'fade'` / `'slide'` set them to `opacity: 0` (and, for `slide`, shifted them 40 px), but `_injectAdSlots()` never handed them to the reveal observer — they never received `mo-visible`, even after `onEnterViewport` had filled them. Slots now go through the same `IntersectionObserver` as items; they still never get `js-mo-item`.
- Fix: **`layout: 'stacked'` overflowed on pages without a global `box-sizing: border-box`.** `.mo-timeline` is `width: 100%` and `stacked` adds a 90 px `padding-left` date gutter, so under the default `content-box` the container grew 90 px wider than the page (464 px at 390 px viewport) and the date was cut off. `.mo-timeline` now carries `box-sizing: border-box` itself — note that any padding you put on the container yourself is now included in its width, too.
- Demo: removed the page-wide `box-sizing` rule that had hidden the `stacked` overflow; the **Ad Slots** tab gained an **Animate** switch (off / fade / slide).

### v2.14.2
- Add: **`LICENSE` file (MIT).** The README linked it and `package.json` declared MIT, but the file itself was missing from the repository and the npm package.

### v2.14.1
- Fix: **card-style ad slots didn't trigger `refresh()`.** `_injectAdSlots()` only set `needsRefresh` when `style: 'fullwidth'`, so a card-style slot — a regular layout element like any item — was inserted without the column/row placement being recalculated. With `layout: 'rows'` this broke the left/right alternation entirely; with `layout: 'fill'` it shifted column assignment for every item after the slot ([#11](https://github.com/MattOpen/moTimeline/issues/11)).

### v2.14.0
- New option **`layout`** — `'fill'` (default, unchanged), `'stacked'` (single column, spine left, date in a gutter) and `'rows'` (like `'stacked'`, but card and date swap sides on every item, one item per row). The date comes from `data-mo-date` / the new `date` field.
- New option **`mirrorText`** — right-hand cards align their text toward the center line. Independent of `layout`.
- Fix: **ad slots were counted as items when paginating.** `_initItems()` took every child from `lastItemIdx` onward, so injected slots picked up `js-mo-item`, counted as entries and were given a badge and arrow. With `interval: 5` over four pages the slots drifted to positions 6, 11, 16, 21 instead of 6, 12, 18, 24, and the item count read 21 instead of 20.

### v2.13.3
- Fix: **ad slots never received the `mo-item` class**, so no layout rule applied to them — slots spanned the full container width instead of one column, got no `float`, and lost the `min-height: 100px` reservation. Because an empty slot then had zero height, the `IntersectionObserver` could fail to reach its 0.5 threshold and `onEnterViewport` never fired. Affects both `style: 'card'` and `style: 'fullwidth'` since v2.11.0 ([#10](https://github.com/MattOpen/moTimeline/issues/10)). `js-mo-item` remains intentionally absent so slots are still never counted as real items.
- Demo: new **Ad Slots** tab on the demo page with a card/fullwidth switch and a live counter of fired slots — the option previously had no demo coverage, which is why the bug went unnoticed.
- Demo: **"Show setup code"** toggle on every demo tab — each panel reveals the exact configuration behind that demo (options, `addItems()` / markup, and the relevant API calls).

### v2.13.2
- Fix: column placement — replaced the `offsetTop` algorithm with a virtual fill-shorter-column calculation

### v2.13.1
- Fix: category filter — correct badge placement and column reflow ([#9](https://github.com/MattOpen/moTimeline/issues/9))

### v2.13.0
- New: **category filtering** — tag items with `categories` (array or space-separated string) and call `filterByCategory(category)` to show only matching items. Pass `null` or `'all'` to clear the filter. The active filter is stored on the instance and applied automatically to items added via `addItems()` or `initNewItems()`, making it fully compatible with infinite scroll / server-side pagination. Column placement recalculates on every filter change so the two-column layout stays correct. New class `mo-filtered-out` is used internally (`display: none`) and new attribute `data-categories` is set on each `<li>`.

### v2.12.1
- Fix: badge width — use `width` instead of `min-width` to prevent oversized badges ([#8](https://github.com/MattOpen/moTimeline/issues/8))

### v2.12.0
- New method `clear()` — removes all `.mo-item` and `.mo-ad-slot` elements from the container and resets internal counters (`lastItemIdx`, `_adRealCount`) without destroying the instance. Active `IntersectionObserver`s are disconnected but kept alive so they re-observe items added by the next `addItems()` call. Use this in React wrappers to reinitialize timeline content when props change without recreating the instance.

### v2.11.0
- New option `adSlots` — inject ad slot `<li>` placeholders at configurable positions (`every_n` or `random` mode) and receive an `onEnterViewport(slotEl, position)` callback exactly once per slot when ≥ 50% of it is visible. Works with `addItems()` and infinite scroll. Slots are removed on `tl.destroy()`. See **Ad slots** section.

### v2.10.0
- New option `renderCard(item, cardEl)` — custom card renderer. When provided, the library skips its built-in card HTML and calls this function instead, passing the item data object and the `.mo-card` div already inserted into the DOM. The library continues to own column placement, spine, badge, arrow, `addItems()`, and scroll pagination. Enables full React component injection via `createRoot(cardEl).render(...)`.

### v2.9.0
- New option `animate` — scroll-triggered animations via `IntersectionObserver`. `'fade'` fades items in as they enter the viewport; `'slide'` slides left-column items from the left and right-column items from the right. `true` defaults to `'fade'`. Speed controlled via `--mo-animate-duration` (default `0.5s`). Works for initial load, `addItems()`, and `insertItem()`.

### v2.8.1
- New method `insertItem(item, index)` — inserts a single item at a specific 0-based index, or at a random position when index is omitted. Badge numbers are re-sequenced automatically.

### v2.8.0
- New: full-width items — add `mo-fullwidth` class to any `<li>` to make it span both columns (two-column mode only). Badge and arrow are hidden automatically; card margin collapses to equal sides via `--mo-card-margin-fullwidth`
- New option `randomFullWidth` (number 0–1 or boolean) — randomly promotes items to full-width during init (`true` = 33% probability)
- New option `cardMarginFullWidth` (string, default `'0.5rem'`) — controls the themed card margin for full-width items

### v2.7.5
- New options `cardMargin` (default `'0.5rem 1.25rem 0.5rem 0.5rem'`) and `cardMarginInverted` (default `'0.5rem 0.5rem 0.5rem 1.25rem'`) — control themed card margins via `--mo-card-margin` and `--mo-card-margin-inverted`

### v2.7.4
- Fix: wrong column placement when adjacent left and right items share the same bottom y-coordinate ([#3](https://github.com/MattOpen/moTimeline/issues/3)) — adds a 1 px tolerance to the column algorithm to absorb `offsetHeight`/`offsetTop` rounding mismatches

### v2.7.3
- Fix: cards misaligned on first load when items contain images ([#2](https://github.com/MattOpen/moTimeline/issues/2)) — layout now re-runs automatically after each unloaded image fires its `load` event, so column placement is correct once images are rendered

### v2.7.2
- Fix: cards misaligned on first load ([#2](https://github.com/MattOpen/moTimeline/issues/2)) — reverted to sequential `offsetTop`-based column algorithm; the batch `offsetHeight` fill-shorter approach produced non-alternating columns

### v2.7.1
- Fix: resize listener not attached when container is empty at init time ([#1](https://github.com/MattOpen/moTimeline/issues/1)) — `addItems()` on an empty timeline now correctly responds to window resize

### v2.7.0
- New option `cardBorderRadius` (string, default `'8px'`) — controls card and banner border radius via `--mo-card-border-radius`
- New option `avatarSize` (string, default `'50px'`) — controls avatar width/height via `--mo-avatar-size`

### v2.6.0
- **Breaking:** `badgeShow` renamed to `showBadge`; `arrowShow` renamed to `showArrow` — consistent `show*` naming alongside `showCounterStyle`

### v2.5.0
- **Breaking:** `showCounter` (boolean) removed — replaced by `showCounterStyle: 'none'`, which preserves center-line spacing with an invisible badge
- `showCounterStyle` now accepts three values: `'counter'` · `'image'` · `'none'`

### v2.4.0
- Added `addItems(items)` — creates and appends `<li>` elements from an array of item objects or a JSON string, then initializes them in one batch
- Badges and arrows now hidden in single-column mode (center-line elements have no meaning without a center line)

### v2.3.0
- Added `showCounterStyle` (`'counter'` | `'image'`) and `showCounter` opacity toggle (consolidated into `showCounterStyle: 'none'` in v2.5.0)
- `data-mo-icon` attribute on `<li>` sets a custom icon in image mode; built-in flat SVG used as fallback

### v2.2.0
- All library-managed classes renamed to consistent `mo-` prefix (`mo-item`, `mo-badge`, `mo-arrow`, `mo-twocol`, `mo-offset`)
- Added parallel `js-mo-*` classes for JS-only selectors alongside `mo-*` styling classes

### v2.1.0
- Opt-in card theme (`theme: true`) with `mo-card`, `mo-banner`, `mo-avatar`
- Badges repositioned to the center line with directional arrows
- CSS custom properties for easy color/size overrides
- Badge offset algorithm: later DOM item always gets the offset on collision

### v2.0.0
- Complete rewrite — removed jQuery, zero dependencies
- Class-based API: `new MoTimeline(element, options)`
- Vite build pipeline: ESM, CJS, UMD outputs
- Debounced resize listener, `WeakMap` instance data storage

---

## License

MIT © [MattOpen](http://www.mattopen.com)
