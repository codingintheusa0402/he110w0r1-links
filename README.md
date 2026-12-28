# he110w0r1-links

Link-in-bio site for **@he110w0r1.oi** (a coding diary: scrapers, automation, 3D, Claude Code projects), plus the
small legal and OAuth pages that the owner's personal publishing tools need.

It is a plain static site: hand-written HTML and one stylesheet. There is no build step, no JavaScript framework,
no package manager and no configuration or environment variables.

## Pages

| Path | What it is |
| --- | --- |
| `index.html` | The link-in-bio page: avatar, handle, bio and link cards (Apify store, GitHub, featured scrapers, Instagram). Korean copy. |
| `privacy.html` | Privacy policy for the publishing tools (Instagram, Threads, YouTube, TikTok uploads of the owner's own content). |
| `terms.html` | Terms of service for the same tools. |
| `deletion.html` | Data deletion instructions: how to revoke the app on each platform and how to request token deletion. |
| `oauth/index.html` | OAuth return page. Shows "Connected" and tells the user to close the tab. If the URL has an `error` query parameter, it prints `error` and `error_description` below the message. |
| `assets/style.css` | Shared stylesheet: dark theme, gradient accent, link cards, and the `.doc` layout used by the legal pages. |
| `assets/avatar.jpg` | Profile picture, also used as the favicon. |
| `.nojekyll` | Empty marker file so GitHub Pages serves the files as they are, without Jekyll processing. |

## Preview locally

All links between pages are relative, so the site works from any folder or sub-path. Serve the repository root with
any static file server:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. To see the error state of the OAuth page, open
<http://localhost:8000/oauth/?error=access_denied&error_description=cancelled>.

## Deploy

Publish the repository root as a static site. The `.nojekyll` file is there for GitHub Pages (Settings → Pages →
deploy from the branch root); any other static host works the same way because nothing needs to be built.

The privacy, terms, data deletion and OAuth page URLs are the kind that platform developer consoles ask for when
registering an app. If the site moves to a different address, update those URLs in each console as well.

## Editing

- **Add or change a link:** copy one of the `<a class="link">` blocks in `index.html`. Each card has an icon
  (`.ico`, an emoji or inline SVG), a bold title and a one-line subtitle, which is cut off with an ellipsis if it is
  too long. `class="link primary"` gives the gradient-filled card used for the top link.
- **Section headings:** `<h2>` elements (`인기 스크래퍼`, `채널`) separate groups of cards.
- **Legal pages:** use `<main class="doc">` for the wider, left-aligned text layout. Update the "Last updated" date
  in `privacy.html` when the policy text changes.
- **Colours:** the palette and gradient are CSS variables at the top of `assets/style.css`.
- The `<!--YT_HE110-->` comment before the footer in `index.html` marks where a YouTube channel card is meant to go.
