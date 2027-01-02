<h1 align="center">Orbit</h1>

<p align="center"><em>Deep teal night with a sand-gold line: pictures open from a growing circle inside a turning ring, and products sit on a circle around the shop's words. For jewellery, watches, perfume and premium goods.</em></p>

<p align="center">
  <a href="https://github.com/jenexio/orbit-theme/releases/latest/download/orbit-theme-1.4.1.zip"><img alt="Download" src="https://img.shields.io/badge/download-orbit--theme--1.4.1.zip-d8b46a?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.1-f1ece2?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20AR-f1ece2?style=flat-square">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-f1ece2?style=flat-square">
</p>

![Orbit: home page on a computer](.github/screens/desktop.png)

| Phone | Arabic | Product page |
|:---:|:---:|:---:|
| <img src=".github/screens/phone.png" width="250" alt="Orbit on a phone"> | <img src=".github/screens/arabic.png" width="250" alt="Orbit in Arabic on a phone"> | <img src=".github/screens/product.png" width="380" alt="Orbit: product page"> |

A theme for [Jenexio](https://jenexio.com) stores, written in Liquid. It works without theme JavaScript:
sliders, menus, gallery, zoom and cart run on the platform's built-in behaviour.

## At a glance

| | |
|---|---|
| **Made for** | Jewellery, watches, perfume and premium goods. |
| **Colours** | <img alt="background #0f2a2b" title="background #0f2a2b" src="https://img.shields.io/badge/background-%230f2a2b-0f2a2b?style=flat-square"> <img alt="surface #163637" title="surface #163637" src="https://img.shields.io/badge/surface-%23163637-163637?style=flat-square"> <img alt="text #f1ece2" title="text #f1ece2" src="https://img.shields.io/badge/text-%23f1ece2-f1ece2?style=flat-square"> <img alt="accent #d8b46a" title="accent #d8b46a" src="https://img.shields.io/badge/accent-%23d8b46a-d8b46a?style=flat-square"> |
| **Fonts** | Cormorant and Manrope · Arabic: Amiri and Tajawal |
| **Corners** | 4 px |
| **Product page** | Picture beside the words: the gallery stays in view while the words scroll |

## Home page

In this order; each one can be moved, hidden or removed in « Personnaliser »:

| Section | What it does |
|---|---|
| **Orbit slider** | Each picture opens from a growing circle inside a dashed ring with a moon in orbit. |
| **Product orbit** | Products placed on a circle around the shop's words (a grid on phones). |
| **Products** | A grid or a row of products from a category, the newest or the ones on sale. |
| **Reviews** | Customer reviews (Marketing → Testimonials); hidden while there are none. |
| **Newsletter** | E-mail sign-up, checked in the browser and on the server. |

The slider takes the store's slides (Marketing → Slides). When there are fewer slides than its setting
« Fill up to this many slides with the newest products », it adds the newest products, so it is never empty. Product pictures are always shown whole, never cut by a shape.

## Every other page

- **Product:** the gallery stays in view while the words scroll; gallery with zoom, option swatches, price and stock left per option, quantity, « Buy now » and « Order on WhatsApp ».
- **Category and search:** product grid, result count, « Sort by » and a price range; the new list comes in place, without a new page.
- **Cart:** a panel at the side of the page and a full page, quantities and totals worked out by the server.
- **About, contact and « page not found ».**
- **Forms:** contact and newsletter are checked in the browser before sending and again on the server; each field shows its own message.
- **Languages:** French, English and Arabic, the whole layout mirrored for Arabic.

## Install

1. Download [`orbit-theme-1.4.1.zip`](https://github.com/jenexio/orbit-theme/releases/latest/download/orbit-theme-1.4.1.zip).
2. In Jenexio: **Online store → Themes → Add a theme → Import a zip**.
3. Open **Personnaliser** to set the colours, fonts and sections, then **Publish**.

## Change the code

The files at the root of this repository are the theme:

```
assets/      base.css (shared by the Jenexio themes) and theme.css (Orbit's own look)
config/      settings and their default values
layout/      the page frame
locales/     words in French, English and Arabic
sections/    one file per section; Orbit's own ones start with « orbit- »
snippets/    small parts used by the sections
templates/   which sections each page shows
```

Edit them in Jenexio's code editor, or here, then zip these folders and import the zip again.

## Changes

**1.4.1**

- The messages to the customer (« The cart has been updated »…) and the cookie banner wear the theme’s style: a thin frame on the night, and a window with a gold button. Six models of each, every detail can be changed in « Customize » → Theme settings.
- « Cookie settings » at the foot of every page: a visitor can change the choice at any time, as the privacy policy says.
- A product with a single photo shows it at its full size when the small pictures are set at the side.
- A long store name or a wide logo fits the top bar of every phone.

**1.4.0**

- The shop, category and search pages have « Sort by » and a price range. The new list comes in place, without a new page; each of the two can be hidden in « Customize ».
- « Only 3 left » is said of the options chosen (size, colour…), and the quantity stops at what is left of them.
- « You may also like » shows the other products of the category again: it stayed empty for a product that has a category.
- On a dark background the store’s logo stays readable: in white when it is see-through, on a light plate when the picture has a background of its own.

**1.3.0**

- The cart icon opens a panel at the side of the page: photo, chosen options (size, colour…), quantity, total, checkout. Four designs, seven ways to open, every detail can be shown or hidden in « Customize » → Header → Cart.
- Any block can be added to the header.

**1.2.0**

- The hero picture rises without a round mask, so it is never cut.
- Its own product page: the picture in the gold ring on the left, the words beside it.
- Small corners on buttons.
- Pictures in this README come from a demo store with products of the theme's own trade.
- Arabic: sale badges read « -20% », words are never pulled apart by letter spacing, and English titles keep their word order.
- The « In stock » green stays readable on dark and light colours.

**1.1.0**

- Its own product page layout.
- Product pictures shown whole everywhere (cards, product page, cart).
- Arabic on phones: the page no longer gets wider than the screen.
- Clearer README with every section explained.

**1.0.0**

- First version.

## Licence

MIT — see [LICENSE](LICENSE).
