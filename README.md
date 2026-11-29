# App privacy policies

Each app gets its own directory. The directory is what the Play listing's
privacy policy URL points at, so it must keep working:

| App | Package | Policy URL |
|---|---|---|
| FamilyGM | `com.bjfhkj.familygm` | https://privacy.fenghongtech.cn/familygm/ |
| Wake Loop | `com.bjfhkj.wakeup` | https://privacy.fenghongtech.cn/wake-loop/ |

`privacy.fenghongtech.cn` is a Cloudflare Worker reverse proxy in front of this
repo's GitHub Pages site. GitHub Pages remains the origin, and the old
`https://sunorr007.github.io/appPrivacy-pages/...` URLs keep working. The Worker
source lives in `sunorr007/app-config/privacy-proxy`.

Existing app links and Play listings can stay on the GitHub Pages URLs; both
serve the same content.

## app-ads.txt (AdMob verification)

`app-ads.txt` sits at the repo root so AdMob finds it at
`https://privacy.fenghongtech.cn/app-ads.txt` (origin:
`https://sunorr007.github.io/appPrivacy-pages/app-ads.txt`). The Worker needs no
change: `/app-ads.txt` is proxied like any other path.

Current content:

```
google.com, pub-7170368975581621, DIRECT, f08c47fec0942fa0
```

One `google.com` line covers every app in the AdMob account; adding an app does
**not** require touching this file. The app only needs the same domain entered as
its developer website in the Play listing.

Rules:

- Plain ASCII, LF line endings, one record per line, no BOM, no blank lines.
  A BOM or a stray leading character makes the first record unparseable.
- Only add a line for another ad network when there is a real account ID for it.
  Comments (`#`) are allowed by the spec but are kept out of this file to stay
  copy-paste identical to the snippet AdMob prints.

See `sunorr007/app-config` README for the full new-app checklist.

## Adding an app

1. `mkdir <app-slug>/`
2. Drop `index.html` (language router), `<app-slug>-en`/`-zh` style pages, or a single `index.html` if the app only needs one language.
3. Push to `main`. GitHub Pages serves this repo from the branch root; the app is then automatically available at `https://privacy.fenghongtech.cn/<app-slug>/` without changing the Worker.

Keep the page self-contained: no external CSS, fonts or scripts. Policy pages must
render behind a captive portal and inside in-app WebViews.
