# 👋 Welcome to the Official LG Hacks Website!

Explore the open-source projects we built during **LG Hacks 2.0** and **LG Hacks 1**:
Check them out on our [Devpost](https://devpost.com/hackathons?search=lg%20hacks) to see all the amazing ideas our participants brought to life.  

## LG Hacks 3.0 homepage

This repository publishes the static build at [lghacks.com](https://lghacks.com/).
The editable Next.js source for this build is [lg-hacks-website-v1 at `9bed3ed`](https://github.com/sahajkhandelwal1/lg-hacks-website-v1/tree/9bed3edc4abcd3332f320031a5bdf4e8931ed02e).

To prepare an update, check out the approved source commit, run `npm ci`, and set
`output: "export"` and `images: { unoptimized: true }` in `next.config.ts`.
Remove the `cacheComponents` and `partialPrefetching` options for this export.
Run `npm run build` and copy the contents of `out/` to the root of this repository.
Replace the previous `_next/` build assets and keep the root `CNAME` and
`.nojekyll` files for GitHub Pages.
