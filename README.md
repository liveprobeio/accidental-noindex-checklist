# Accidental Noindex: How One Tag Makes Your Page Invisible to Google

Google cannot see your page. You told it not to.

Have you ever shipped a noindex to production, yes or no? One noindex tag and your page disappears from Google. No error, no warning, just zero traffic.

Watch: https://youtube.com/shorts/r_e66qZZR_4
Read: https://dev.to/liveprobeio/accidental-noindex-how-one-tag-makes-your-page-invisible-to-google-57id

## Pre-launch checklist

- [ ] Meta robots: production pages you want found must not contain `noindex`.
- [ ] `X-Robots-Tag` header: check it, it can block indexing when HTML looks clean.
- [ ] `robots.txt`: important paths must not be disallowed.
- [ ] Sitemap: indexable-only, canonical live URLs, no staging/redirected/noindex pages.
- [ ] Staging deploys: never copy staging SEO settings or environment flags to production unchecked.
- [ ] Test after every deploy: homepage and key landing pages.
- [ ] Monitor SEO with uptime, SSL expiry and broken links.

LiveProbe is a free website health checker and monitoring tool. Catch silent breaks before your users do.

Run the free noindex check: https://liveprobe.io/tools/noindex-checker?utm_source=github&utm_medium=organic&utm_campaign=noindex

Comment NOINDEX.
