# he110w0r1-links

Link-in-bio page for the **@he110w0r1.oi** coding-diary account, plus the privacy, terms, data-deletion and OAuth
return pages that the account's personal publishing tools point to when they connect to Instagram, Threads, YouTube
and TikTok.

It is a plain static site: hand-written HTML and one CSS file, no build step, no JavaScript framework, no tracking.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Link-in-bio page: avatar, handle, bio, a highlighted link to the K-Data Lab scraper store on Apify, GitHub, four "인기 스크래퍼" (popular scrapers) links and an Instagram link under "채널" (channels). |
| `privacy.html` | Privacy policy for the publishing tools (owner-only use, tokens kept on the owner's computer, no analytics). |
| `terms.html` | Terms of service for the publishing tools. |
| `deletion.html` | How to revoke the app and request token deletion (Instagram DM). |
| `oauth/index.html` | OAuth redirect target. Shows "연결 완료 · Connected"; if the URL has `?error=...` it also shows the `error` and `error_description` query values. |
| `assets/style.css` | Shared dark theme (black background, gradient avatar ring and highlight card, frosted link cards). `.doc` styles the text pages. |
| `assets/avatar.jpg` | Avatar and favicon. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is (no Jekyll processing). |

`index.html` contains an HTML comment `<!--YT_HE110-->` just before the footer; it is a placeholder spot for a
YouTube channel link and renders nothing.

## Run locally

No dependencies. Open `index.html` in a browser, or serve the folder so the relative links behave like the live site:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Deploy

The repo is set up for GitHub Pages (`.nojekyll` at the root, all paths relative). Serve it from the root of the
default branch; any push to that branch updates the site. There is no `CNAME` file, so it is served on the default
GitHub Pages address unless a custom domain is set in the repo's Pages settings.

## Editing

- **Add a link:** copy an existing `<a class="link" ...>` block in `index.html`. The icon goes in `<div class="ico">`
  (an emoji or an inline SVG), the title in `<b>` and the subtitle in `<span>`. Add `primary` to the class for the
  gradient highlight card.
- **Add a section heading:** `<h2>Heading</h2>` between link blocks.
- **Policy pages:** update the "Last updated" date in `privacy.html` when you change its wording.
- Colours and the gradient live in the `:root` variables at the top of `assets/style.css`.
