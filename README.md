# SHOMOUKH | شموخ

Static store (abayas and dresses) in Arabic, English, French and Spanish. No build step or install.

## Run
Open `index.html` in a browser.

## Files
Keep all files together in one folder.
- `index.html`: pages, styles, scripts, fonts, translations, products
- `1.jpg` to `25.jpg`: product photos (1-15 abayas, 16-25 dresses)

## Edit prices
In `index.html`, find `EDIT PRICES HERE`. `PRICES` is in SAR, one line per product.
Set `DELIVERY` (0 = free). Until it is set, order totals are not calculated.
`CONTACT` (just after) is still a placeholder.

## Publish with GitHub Pages
1. Create a repository and upload the contents of this folder (all files, at the top level).
2. Settings > Pages > Deploy from a branch > `main` / root.

## Not included yet
- Orders are not sent or stored automatically: the customer copies the details and sends them on Instagram.
- Visa is disabled. It needs a merchant account (Moyasar, Tap or HyperPay), a publishable key, and secret and webhook keys on a secure server.
  Never put secret keys in this repository. GitHub Pages cannot run a payment server; check GitHub's rules on using Pages for commercial stores.
