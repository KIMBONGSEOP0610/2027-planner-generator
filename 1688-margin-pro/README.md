# 1688 Margin & Option Pro

A single-file static tool for Korean resellers sourcing from 1688: landed cost with duty and
VAT, break-even price per marketplace, and a Chinese option / fibre-content translator.

- Live: https://kimbongseop0610.github.io/2027-planner-generator/1688-margin-pro/
- Paid plan: https://rosybloom01.gumroad.com/l/1688-margin-pro (US$7 / month, license key)
- Gumroad product id used by the in-page license check: `U0u0BNbHeEMqS_Ffd7dP-Q==`

## What it calculates

Per unit landed cost (KRW) from: 1688 unit price (RMB) x quantity x exchange rate, China inland
freight, forwarder freight (max of weight rate x kg and volume rate x CBM), duty on the dutiable
value (goods + freight), 10% VAT on (dutiable value + duty), clearance fee, origin-labelling and
packaging per unit.

For Smart Store (5.85%), Coupang (10.8%, optional Rocket Growth in/out fee) and an own shop
(3.3% PG fee) it shows break-even price, target-margin price, net profit per unit, and the number
of units needed to recover the initial purchase.

## Free vs Pro

Free: the whole calculator, 3 lines of option translation once a day, saving 2 products.
Pro: unlimited translation with CSV export, unlimited saved products with a comparison CSV.

License keys are verified in the browser against `https://api.gumroad.com/v2/licenses/verify`
(CORS: the endpoint returns `access-control-allow-origin: *`, so no server is needed). Refunded,
charged-back, ended or failed subscriptions are refused. Nothing is sent anywhere else; inputs
stay in `localStorage`.

## Files

- `index.html` - the whole app (no external dependencies)
- `margin-preview.png` - Open Graph image

Source, dictionaries and the verification scripts live in `pipeline-30d/webtools/1688-margin-pro/_src/`.
