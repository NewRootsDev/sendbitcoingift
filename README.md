# sendbitcoingift.com

Single-page gift concierge site for New Roots Development, LLC, served by GitHub Pages at `https://sendbitcoingift.com/`.

- `index.html` is the whole site. No scripts, no external requests, no build step.
- `CNAME` binds the custom domain. Do not delete it.
- `robots.txt` and `sitemap.xml` are static. Update `lastmod` in the sitemap when `index.html` changes.
- The site never holds money or bitcoin. Keep that line true in any copy change.
- Copy rules: no em dashes, American spelling, say what each option costs plainly (including fees that make the paying option look worse). The referral disclosure stays above the fold.

## Links to maintain
- River referral link (New Roots business account, Settings > Referral rewards): `https://river.com/invite?r=H2PRLNTKVQ`. Asked River (Maddi Clyne, Dec 13 2026) whether a referral link may be used on a public site and how to move to the Partner program. Change the copy if River says no.
- Fold Bitcoin Gift Card: plain link `https://foldapp.com/bitcoin-gift-card` until the Fold affiliate account (Impact) is approved. Then swap in the Impact tracking link. Fold's published affiliate pay was $9 per gift card sale (Nov 2025 launch); confirm in Impact.
- Coincards was left off on purpose: it sells brand gift cards you pay for with bitcoin, not bitcoin gifts, and pays 0.5 percent.

## DNS (domain at Unstoppable Domains)
Same records as the other sites. See `..\DNS.md`: four A records for @ (185.199.108.153, .109.153, .110.153, .111.153) and CNAME www to newrootsdev.github.io. Then `gh api -X PUT repos/NewRootsDev/sendbitcoingift/pages -F https_enforced=true`.

Created 2026-12-13.
