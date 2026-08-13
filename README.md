# Subramanyam M N

Most marketers can't build. Most builders can't position. I do both — strategy,
creative and SEO, on sites I wrote myself.

Chennai. Tamil and South Indian advertising, mostly.

## What I build

- Custom PHP sites with their own CMS portals. Four in production. No WordPress,
  no page builder, no monthly SaaS bill for the client.
- AI content systems that write and publish SEO posts straight into those CMSes
- Claude Code agents that produce ad creative at volume
- SEO end to end — the audit, the content, and the tooling that measures it

## Currently working on

Getting flatfile-php-cms to measured test coverage. The admin templates are
only exercised incidentally right now, and I'd rather know that than assume it. If an idea can't survive on my own brand first, I don't sell it.

## Stack

PHP 8.2+ · MySQL/MariaDB · Tailwind · vanilla JS · Claude Code · shared hosting,
deliberately

## Pinned work

- **[flatfile-php-cms](https://github.com/Subramanyam2312/flatfile-php-cms)**
  — a CMS with no database, distilled from four client builds. The data store
  can't be read over HTTP even when the `.htaccess` protecting it doesn't run.
  I shipped that bug once; this is the fix, generalised.
- **[bulk-ads-agent](https://github.com/Subramanyam2312/bulk-ads-agent)**
  — a Claude Code agent that turns one reference ad into fifty testable
  variations. Deconstruct the layout, vary the message across ten angles,
  render the matrix. The copy is the variable, not the template.
- **[subramanyam-agency](https://github.com/Subramanyam2312/subramanyam-agency)**
  — a marketing site with a real CMS behind it, in plain PHP. Firewall, SEO
  scoring, WebP pipeline, token API. Two dependencies total.
- **[hostinger-php-deploy](https://github.com/Subramanyam2312/hostinger-php-deploy)**
  — what four production deploys taught me about shared hosting. The MariaDB
  syntax that breaks your migration. The proxy header that loops your redirect.

## Contact

subramanyam.2312@gmail.com · [subramanyammn.in](https://subramanyammn.in)
