# collect.awalkaday.art

The collector's shop of the [awalkaday.art](https://awalkaday.art) Photography Collection: black-and-white photographs by Chris-Armel Iradukunda (daqhris), minted on the Ethereum blockchain and sold through [Manifold](https://manifold.xyz) widgets.

Static pages, built by GitHub Pages with [Jekyll](https://jekyllrb.com/). The home page runs no script. Manifold's scripts load only on the page of a photograph that is for sale.

## Put a photograph on sale

1. Create the listing on Manifold and note its **listing ID** and the **client ID** of your app.
2. Add two square images to `assets/photos/`: `NAME-1024.jpg` and `NAME-512.jpg`. The files in `images/fulls` and `images/thumbs` of [awalkaday-art](https://github.com/awalkaday/awalkaday-art) already have the right sizes.
3. Copy a file in `_works/`, rename it `NAME.md` and edit its fields.

`gallery_id` links the page to the same photograph on awalkaday.art. Link back by adding a `shop:` line in `_data/photos.yml` of awalkaday-art.

The photograph appears on the home page, in the sitemap, and at `https://collect.awalkaday.art/NAME/`.

## Change a text or a translation

The home page exists in English, French and Dutch. All its words are in `_data/home.yml`. For a place name that is new to the shop, add its translation under `places`.

## After a sale, or a price change

Edit the file in `_works/`: set `status: sold`, or change `price`. A sold photograph keeps its page, marked "Collected", without the purchase panel.

## Preview locally

```
jekyll serve
```

Then open <http://localhost:4000>.

## Where things are

| Path | Role |
|---|---|
| `_works/` | one file per photograph |
| `_data/home.yml` | words of the home page, in three languages |
| `ai/`, `works.json`, `llms.txt` | welcome page, data and entry point for AIs; the data comes from `_works/` |
| `_config.yml` | contract address, Manifold versions and IDs |
| `_layouts/`, `_includes/` | page templates |
| `assets/css/shop.css` | all styles |
| `docs/ROADMAP.md` | next steps and maintenance |

## Licences

Code: [European Union Public Licence 1.2](LICENSE). Photographs: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.en). Font: [Source Sans 3](assets/fonts/LICENSE.md), SIL Open Font License.
