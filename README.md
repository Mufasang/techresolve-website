# TechResolve website

The public website for **TechResolve**, an IT consultancy in Lekki, Lagos: networks, firewalls and security, ISO 27001 compliance, custom CRMs, call centres (3CX, XCALLY, Issabel), cloud and Kubernetes, and managed IT support.

The site is a single self-contained page, `index.html`, with no build step. Its logos are embedded in the page; the files in `assets/` are copies for other uses.

## Hosting

Served with GitHub Pages from the `main` branch root. To use the custom domain `techresolve.ng`, add a `CNAME` file containing `techresolve.ng` and point the domain's DNS at GitHub Pages:

- `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `CNAME` record for `www`: `<username>.github.io`

## Editing

Open `index.html` in any editor. Services, steps and experience are short arrays near the bottom of the file; the WhatsApp number is the `WA` constant in the script and the number shown in the contact section.
