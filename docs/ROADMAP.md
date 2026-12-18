# Roadmap

## Step 1. A page for every photograph (done, 18 December 2026)

Merged in #1. The purchase panel was checked on the live site without a wallet: right title and price. Still to confirm by hand:

- [ ] the connect button works with a wallet extension on a computer
- [ ] "Open in MetaMask" opens the right page on a phone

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

## Step 3. One photograph, shown once (set aside)

Replacing the full Manifold panel with its small widgets was judged too risky for the benefit (December 2026). The small widgets could not be confirmed to work outside the live shop.

## Step 4. Connect the gallery and the shop (prepared)

- [x] Each photograph page links to the same photograph on awalkaday.art
- [x] Home page and buying steps in English, French and Dutch
- [x] On awalkaday.art, the viewer links to the shop: branch `feature/shop-links` of awalkaday-art
- [ ] Collected photographs. For each one, with the collector's agreement: photograph number, sale date, and the name or address to show. Add a file in `_works/` with `status: sold`.

## Settings to check in your accounts

- **Infura:** the key is visible in the page, which is normal for a browser key. Restrict it to `collect.awalkaday.art` if it is not already.
- **Creator name:** the Manifold panel shows `0xb5e...c82` instead of `daqhris.eth`. Setting the ENS primary name of that address may fix it.
- **Collection size:** the shop says 263 photographs; `images/fulls` in awalkaday-art holds 261 files.

## Maintenance

- Every three months: open each page, confirm that price and status match the panel, read the [Manifold version notes](https://docs.manifold.xyz/manifold-for-developers/resources/widgets/marketplace-widgets/version-change-notes.md).
- After each sale: set `status: sold`.
- Branches: rename `replit` to `main` once the old `main` (initial commit only) is deleted, and check the GitHub Pages source afterwards.
- `.replit` and `replit.nix` can go if the project is no longer opened on Replit.
