# he110w0r1-links

Link-in-bio site for **@he110w0r1.oi** (Coding Diary). It is a plain static site: hand-written HTML and one
stylesheet, with no build step, no JavaScript framework, and no analytics.

It also hosts the policy and OAuth return pages that the owner's personal publishing tools (Instagram, Threads,
YouTube, TikTok uploaders) point to when they register as apps.

## Pages

| Path | What it is |
| --- | --- |
| `index.html` | Link-in-bio page: avatar, handle, bio, the Apify store (K-Data Lab), GitHub, popular scrapers and the Instagram channel. Korean UI. |
| `privacy.html` | Privacy policy for the publishing tools (owner-only use, tokens stay on the owner's computer, no tracking). |
| `terms.html` | Terms of service for the publishing tools. |
| `deletion.html` | Data-deletion instructions (revoke the app in each platform's settings, or request deletion by Instagram DM). |
| `oauth/index.html` | OAuth redirect target. It shows "Connected" and, if the URL has `?error=...&error_description=...`, prints that error. |
| `assets/style.css` | Shared dark theme (gradient avatar ring, glass link cards). `.doc` is the layout for the text pages. |
| `assets/avatar.jpg` | Avatar, also used as the favicon. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running Jekyll. |

## Run locally

No install is needed. Open `index.html` in a browser, or serve the folder so relative links behave like the live site:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Deploy

The site is built to be served from the repository root by GitHub Pages (that is why `.nojekyll` is there). Pushing
to the Pages branch publishes it. There is no build step or configuration file.

## Editing

- **Add or change a link:** copy an existing `<a class="link" ...>` block in `index.html`. Each one has an `.ico`
  (emoji or inline SVG) and a `.t` block with a bold title and a one-line `<span>` subtitle. Add `primary` to the
  class to get the gradient highlight card. `<h2>` adds a section heading.
- **Section placeholder:** `index.html` has an `<!--YT_HE110-->` comment just before the footer. It marks where a
  YouTube channel link can be added later.
- **Policy pages:** when you change `privacy.html`, update its "Last updated" date as well.
- **Colours:** the theme variables (`--bg`, `--card`, `--fg`, `--mute`, `--grad`) are at the top of `assets/style.css`.
