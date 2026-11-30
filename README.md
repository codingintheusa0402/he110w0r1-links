# he110w0r1-links

This is a static link-in-bio site for **@he110w0r1.oi** (a coding diary covering Claude Code, scrapers, 3D and automation). It also holds the
privacy policy, terms, data-deletion page and OAuth return page that the owner's personal publishing tools need when they connect to
Instagram, Threads, YouTube and TikTok.

The site is plain HTML and one CSS file. It has no build step, no dependencies and no analytics.

## Pages

| File | What it is |
|------|------------|
| `index.html` | Link-in-bio page: avatar, handle, bio, the K-Data Lab scraper store on Apify, GitHub, four featured scrapers and the Instagram channel. Footer links to the privacy policy. |
| `privacy.html` | Privacy policy for the publishing tools. Tokens stay on the owner's computer, there is no tracking, and no data about other people is collected. |
| `terms.html` | Terms of service. These are personal publishing utilities and are not offered to the public. |
| `deletion.html` | Data-deletion instructions: how to revoke the app on each platform, and token deletion on request by Instagram DM. |
| `oauth/index.html` | OAuth redirect target. It shows "연결 완료 · Connected". If the URL has `?error=…&error_description=…`, the page shows that error. |
| `assets/style.css` | Shared dark theme with a gradient accent. Link cards (`a.link`, `a.link.primary`) are used on the home page, and the `.doc` layout is used on the policy pages. |
| `assets/avatar.jpg` | Avatar and favicon. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll. |

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

You can also open `index.html` directly in a browser. All paths are relative.

## Deploy

The repo is set up for GitHub Pages (`.nojekyll` at the root). Pushing to the branch that Pages serves publishes the site. Nothing needs
to be built.

## Editing

- **Add a link:** copy one of the `<a class="link" …>` blocks in `index.html`. It needs an `.ico` (an emoji or inline SVG) and a `.t`
  with a `<b>` title and a `<span>` subtitle. Add the `primary` class to give a card the gradient style.
- **Sections:** an `<h2>` starts a new group (for example `인기 스크래퍼` or `채널`).
- `<!--YT_HE110-->` in `index.html` is a placeholder comment. Nothing is rendered there yet; it marks where a YouTube channel link can go.
- When you change `privacy.html`, also update its "Last updated" date.
