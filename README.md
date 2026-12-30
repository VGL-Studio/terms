# VGL Studio — Terms & Policies

Privacy Policy and Terms of Service pages for VGL Studio apps, hosted on GitHub Pages (Jekyll).

**Live site:** https://vgl-studio.github.io/terms/

## Privacy Policy URLs (copy & paste into store consoles)

```
https://vgl-studio.github.io/terms/cat-translator/privacy
https://vgl-studio.github.io/terms/diy-wallpaper/privacy
https://vgl-studio.github.io/terms/trending-clicker/privacy
https://vgl-studio.github.io/terms/boomtap-2player/privacy
https://vgl-studio.github.io/terms/hand-control/privacy
https://vgl-studio.github.io/terms/com.vgl.qrcode.scanner/privacy
https://vgl-studio.github.io/terms/dog-translator/privacy
https://vgl-studio.github.io/terms/photune/privacy
https://vgl-studio.github.io/terms/pocawall/privacy
https://vgl-studio.github.io/terms/diy-wallpaper-maker/privacy
```

**No trailing slash.** This site serves `/<slug>/privacy`; adding a `/` at the end returns 404.
Paste the URLs exactly as written above.

## All Policy Links

| App | Privacy Policy | Terms of Service |
|-----|----------------|------------------|
| Cat Translator | https://vgl-studio.github.io/terms/cat-translator/privacy | https://vgl-studio.github.io/terms/cat-translator/terms |
| Wallpaper Maker: DIY Collage | https://vgl-studio.github.io/terms/diy-wallpaper/privacy | https://vgl-studio.github.io/terms/diy-wallpaper/terms |
| Trending Clicker | https://vgl-studio.github.io/terms/trending-clicker/privacy | — |
| BoomTap: 2Player | https://vgl-studio.github.io/terms/boomtap-2player/privacy | — |
| Hand Control | https://vgl-studio.github.io/terms/hand-control/privacy | https://vgl-studio.github.io/terms/hand-control/terms |
| Scanly: QR Code Reader | https://vgl-studio.github.io/terms/com.vgl.qrcode.scanner/privacy | https://vgl-studio.github.io/terms/com.vgl.qrcode.scanner/terms |
| Dog Translator | https://vgl-studio.github.io/terms/dog-translator/privacy | https://vgl-studio.github.io/terms/dog-translator/terms |
| Photune | https://vgl-studio.github.io/terms/photune/privacy | https://vgl-studio.github.io/terms/photune/terms |
| Pocawall (in-app links of app version 1.1.0) | https://vgl-studio.github.io/terms/pocawall/privacy | https://vgl-studio.github.io/terms/pocawall/terms |
| DIY Wallpaper: Dynamic Themes (Pocawall from app version 1.1.1) | https://vgl-studio.github.io/terms/diy-wallpaper-maker/privacy | https://vgl-studio.github.io/terms/diy-wallpaper-maker/terms |

## Adding a New App

1. Create a folder named after the app slug (e.g. `my-app/`).
2. Add `privacy.md` (and `terms.md` if needed) with this frontmatter:
   ```yaml
   ---
   layout: default
   title: "Privacy Policy - My App"
   permalink: /my-app/privacy
   ---
   ```
   Quote the `title` if it contains a colon (e.g. `"Privacy Policy - Scanly: QR Code Reader"`) —
   an unquoted colon breaks YAML parsing and the Pages build fails silently. Check a failed build
   with `gh api repos/VGL-Studio/terms/pages/builds/latest --jq '.status, .error.message'`.
3. Do **not** put a trailing slash in `permalink`. This site serves `/<slug>/privacy`; the
   trailing-slash form returns 404.
4. Add the links to `index.md` and to this README.
5. Commit and push to `main`; GitHub Pages rebuilds automatically. Verify the page returns 200
   before pasting the URL into any store console.

The public URL always follows the pattern: `https://vgl-studio.github.io/terms/<slug>/<privacy|terms>`

**Note on slugs:** most apps use a kebab-case brand slug. Scanly deliberately uses its package name
(`com.vgl.qrcode.scanner`) so the policy URL maps one-to-one with the app on Google Play. Both styles
work; follow whichever an app already uses.
