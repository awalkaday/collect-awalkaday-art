# Roadmap

## Step 1. Pages of its own for every photograph (this branch)

Static home page, one page per photograph, the visual identity of awalkaday.art. The Manifold widget versions and IDs are the ones already in production.

After merging, check on the live site:

- [ ] each photograph page shows the purchase panel with the right title and price
- [ ] the connect button works with a wallet extension on a computer
- [ ] "Open in MetaMask" opens the right page on a phone

To go back: revert the merge commit.

## Step 2. Let any phone wallet connect

1. Create a free WalletConnect project and copy its project ID.
2. In `_config.yml`, set `connect_version: "3.3.0"` and `marketplace_version: "3.9.1"`. They must move together: Marketplace 3.5.0 and above requires Connect 3.0.0 and above.
3. In `_layouts/work.html`, add `data-multi="true"`, `data-wallet-connect-project-id` and `data-fallback-provider` to the connect widget, and `data-wallet-connect-project-id` to the listing widget.
4. Test with a small listing before relying on it.

Once versions are settled, add `integrity` hashes to the Manifold scripts:

```
curl -s URL | openssl dgst -sha384 -binary | openssl base64 -A
```

Then write a real security policy for photograph pages, starting from the list of hosts the widgets contact.

## Step 3. One photograph, shown once

The full Manifold panel repeats the photograph and its facts. Smaller widgets exist (`m-listing-price`, `m-listing-bid-form`). Try them beside the photograph, in place of the full panel.

## Step 4. Connect the gallery and the shop

- In awalkaday-art, fill `_data/photos.yml` for the three photographs, with a link to their shop page.
- Add French and Dutch versions of the home page and the buying steps.
- Show a few collected photographs, with the collector's agreement.

## Step 5. Open the door to people without a wallet

- Signed prints, or a print offered with the token.
- Payment by card or bank transfer by request, with the token sent afterwards.

Both change the sentence "No physical prints are on sale here" and bring consumer and tax obligations in Belgium. Take advice first.

## Maintenance

- Every three months: open each page, confirm that price and status match the panel, read the [Manifold version notes](https://docs.manifold.xyz/manifold-for-developers/resources/widgets/marketplace-widgets/version-change-notes.md).
- After each sale: set `status: sold`.
- Branches: rename `replit` to `main` once the old `main` (initial commit only) is deleted, and check the GitHub Pages source afterwards.
- `.replit` and `replit.nix` can go if the project is no longer opened on Replit.
