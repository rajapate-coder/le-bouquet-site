# Alzaria Floral Boutique

Static preview site, served with GitHub Pages from the `main` branch root.

## Custom domain

The site is set up for `www.alzariafloralboutique.com` (the `CNAME` file). The bare domain redirects to `www`.

DNS records to add at the registrar:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | rajapate-coder.github.io |

Then in GitHub: Settings > Pages > Custom domain should show `www.alzariafloralboutique.com`. Once the DNS check passes, tick "Enforce HTTPS".

## Visit and order-form counts

The site uses [GoatCounter](https://www.goatcounter.com) (free, no cookies, no consent banner needed) under the site code `alzaria`. Dashboard: https://alzaria.goatcounter.com

- **Pageviews** are counted automatically.
- **`order-form-sent`** is counted each time the order form is delivered to FormSubmit successfully. This is the number of client requests.
- **`order-form-failed`** is counted when a send fails (the visitor sees "please call or email us").

Only the event name and time are recorded. Names, phone numbers, emails and messages from the form are never sent to GoatCounter; they only go to the inbox via FormSubmit.

If the `alzaria` code is ever changed, update the `data-goatcounter` URL near the bottom of `index.html`.
