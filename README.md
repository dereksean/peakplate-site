Peak Plate's public pages, published via GitHub Pages at https://dereksean.github.io/peakplate-site/.

- `index.html`: the privacy policy (a single static page with no scripts or external assets). Both app stores link to the site root, so it stays there.
- `app/index.html`: the landing page every post and ad links to, at https://dereksean.github.io/peakplate-site/app/. Its `?c=` parameter (`site`, `video`, `videoboost`, `coach`, `searchads`) picks the campaign links on the store badges (`app/campaign.js`); anything else means `site`.
- `app/coach.html`: the share page for coaches and team parents: what the app does, what it costs, how to share it, the privacy promise, and store badges on the `coach` campaign. It has carried no team offer or codes since 2026-11-20.

The pages load nothing from other sites, set no cookies and keep no analytics.
