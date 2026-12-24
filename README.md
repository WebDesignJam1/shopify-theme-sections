# Shopify theme sections

Online Store 2.0 sections that drop into a theme without an app. Every text, color and image is editable in the theme editor. No jQuery and no external files.

| Section | What it does |
| --- | --- |
| [`wdj-faq.liquid`](sections/wdj-faq.liquid) | FAQ accordion on native `<details>` with `FAQPage` structured data |
| [`wdj-before-after.liquid`](sections/wdj-before-after.liquid) | Before and after image slider with touch and keyboard support, responsive images |
| [`wdj-free-shipping-bar.liquid`](sections/wdj-free-shipping-bar.liquid) | Free shipping progress that updates when the cart changes |

## Install

1. Shopify admin → Online Store → Themes → Edit code.
2. In the `sections` folder add a new file with the same name and paste the code.
3. Open the theme editor, click Add section and pick it from the list.

With Shopify CLI:

```bash
cp sections/*.liquid path/to/your-theme/sections/
shopify theme push --unpublished
```

Test on an unpublished copy of the theme first.

## Cart updates

The shipping bar listens to the `cart-update` event in Dawn and themes based on it. In other themes, dispatch this event after the cart changes:

```js
document.dispatchEvent(new CustomEvent('cart:updated'));
```

The goal is one amount in the store currency. A store that sells in several currencies through Shopify Markets needs a goal per market, so check that before using it there.

## License

MIT
