# Cropsify Connect website

Static Cloudflare Pages site for cropsconnect.com.

Public files live in `site/`. A push to `main` publishes that folder. There is no build step and no GitHub Actions workflow.

`wrangler.toml` names the Pages project. It holds no token and no account id. The project name in this file matches the dashboard project `cropsconnect-website`.

Do not add a `send_email` binding. On this Cloudflare account, Pages rejects that binding and the production deploy fails.

The contact form and the retailer placard form open the visitor’s email app to info@cropsify.com. They do not send mail through Cloudflare.

Local check:

    python3 -m http.server 8080 -d site

That server does not remove `.html` from the address. Cloudflare Pages serves `site/faq.html` at both `/faq` and `/faq.html`.
