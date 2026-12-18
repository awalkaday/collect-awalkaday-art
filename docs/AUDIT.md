# Audit, 18 December 2026

Scope: branch `replit` at `6f252f4` and the live shop, opened in Chrome without a wallet at 500, 1040 and 1280 px wide. No wallet was connected and no purchase was attempted.

What works: the three listings (6521, 6519, 6522) load, each at 0.1 ETH with "1 of 1 left". The http address opens as https.

## Ranked findings

| # | Finding | Effect | State on `revamp/shop-pages` |
|---|---|---|---|
| 1 | Connect Widget 2.2.4 has no WalletConnect; that needs 3.0.0 or above. Without a wallet extension the only button is "Install Wallet". | Nearly all phone visitors cannot buy | Partly fixed: "Open in MetaMask" button. Full fix: roadmap step 2 |
| 2 | No photograph, title or price exists in the HTML. All of it arrives with the widgets, after several seconds of grey blocks. | Slow first view; search engines and link previews see no artwork | Fixed |
| 3 | All photographs share one URL and one preview image, the logo. | A single photograph cannot be shared or indexed | Fixed: one page each |
| 4 | `repl-auth-v2.js` from replit.com loads on every visit and does nothing here. | Needless third-party code on a page that handles wallets | Fixed: removed |
| 5 | Restricted Token script is loaded from `/latest/` with CSS 0.1.0, and displays nothing. | Code can change without notice | Fixed: removed |
| 6 | The security policy is written `<meta name="Content-Security-Policy">`. Browsers only read `http-equiv`. | No protection at all | Fixed on the home and 404 pages; open on photograph pages |
| 7 | Licence conflict: the page says EUPL 1.2, branch `main` holds MPL 2.0, and the deployed branch has no licence file. | Unclear terms for reuse | Fixed here: EUPL 1.2, as in awalkaday-art. `main` is untouched |
| 8 | On narrow screens the header keeps 5em side padding and a half-width column. | Text squeezed, photographs pushed down | Fixed |
| 9 | Invalid HTML: script between head and body, style after body, `id="marketplace"` three times, link inside a button, h1 followed by h3, `</br>`, `target="blank"`. | Accessibility and maintenance | Fixed |
| 10 | Dead files: `style.css` is empty; `script.js` is never loaded and is cut off mid-function. | Confusing for contributors | Fixed: removed, still in git history |
| 11 | Bootstrap 4.0.0 (2018) is loaded whole for one layout. | Extra weight | Fixed: one 5 KB stylesheet |

## To check by hand

- **Infura key.** It is visible in the HTML, which is normal for a browser key. In the Infura dashboard, restrict it to `collect.awalkaday.art`, or others can use up its quota.
- **Manifold client IDs.** Also public by design. Check that each app's redirect URI is this domain only.
- **Collection size.** The shop says 263 photographs; `images/fulls` in awalkaday-art holds 261 files. The total on the contract was not checked.
- **Creator name.** The widget shows `0xb5e...c82` instead of `daqhris.eth`. Setting the ENS primary name of that address may fix it.
