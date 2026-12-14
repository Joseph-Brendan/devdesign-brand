# Dev and Design brand assets

The single source of truth for Dev and Design's brand files. Everything inside `public/` is published at:

**https://devdesign-brand.jbrendan86.workers.dev**

A file at `public/logo/stacked.svg` is live at `https://devdesign-brand.jbrendan86.workers.dev/logo/stacked.svg`, usually within two minutes of being committed.

## What's here

| Folder | Contents |
| --- | --- |
| `public/logo/` | Stacked (primary), horizontal (website) and box logos as SVG, plus PNG copies in `png/`. Letters are outlined, so they look the same everywhere. |
| `public/fonts/` | Geist and Geist Mono web fonts with `fonts.css`. Free under the SIL Open Font License. |
| `public/social/<campaign>/` | Social media posts, banners, profile pictures and videos, one folder per campaign. |
| `public/print/` | Letterhead and other print templates. |
| `public/manifest.json` | A list of every file and its full link, for websites and tools. |
| `public/index.html` | The brand portal: previews, downloads and copy-link buttons. |

## Rules

1. **Only `public/` is published.** Files outside it never reach the web.
2. **Names use lowercase letters and hyphens**, and include the platform, the size and a version, for example `ig-post-cohort-12-1080x1350-v1.png`.
3. **Core logo files keep their names forever.** Websites link to them directly, so renaming one breaks every page that uses it.
4. **Campaign files get a new version number when they change** (`-v2`), so nobody sees an old copy their browser saved.
5. **One folder per campaign** inside `public/social/`, named `YYYY-MM-campaign-name`.

## Adding files without code

Open the right folder inside `public/` on GitHub, click **Add file**, then **Upload files**, drag the files in, and click **Commit changes**.

## For developers

Store the hub address in one setting and build every link from it:

```
ASSET_BASE = https://devdesign-brand.jbrendan86.workers.dev
```

If the brand moves to its own domain later, only this setting changes.
