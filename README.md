# Dialup for Hugo

A free personal-homepage theme for Hugo, in the style of the hand-made web around 1999:
Georgia and Verdana, link blue and visited purple, bevelled buttons, a "What's new" log, a
links page, 88x31 buttons and a webring.

It borrows the vocabulary of that web, not its problems. Pages are fast, accessible and
work down to 320px. There's no hit counter, no guestbook spam, and nothing blinks.

This is the Hugo version of the [Astro theme of the same name](https://pixelraider.com/themes/dialup/).
It uses the same stylesheets and demo content, and builds with Hugo alone: no Node, no npm.

The demo is the homepage of **Wren Halvorsen**, a fictional repairer of old computers.
Replace her with yourself.

Made by [PixelRaider](https://pixelraider.com/themes/dialup/).

![Dialup: a homepage with a news ticker, a What's new log and a Link to me box](images/screenshot.png)

## Features

- **Homepage as an index.** A short welcome, then What's new, the latest journal posts and
  every project, with a sidebar for your button, your webring and how to reach you.
- **88x31 buttons, drawn from config.** Describe a button in `hugo.toml` (label, second
  line, colours) and the theme draws it as a pixel-exact SVG at build time. Your own GIF
  or PNG buttons work too.
- **"Link to me" box.** Your own button with copy-paste HTML for other people's sites. The
  button is also served at `/88x31.svg`, and at `/88x31.png` if you supply the PNG.
- **What's new log and ticker.** One JSON file feeds the log on the homepage, the full log
  at `/new/`, and a ticker under the masthead. The ticker pauses on hover, turns into a
  plain list on keyboard focus, has a Stop button, and never moves for visitors who prefer
  reduced motion.
- **Projects** with a grid, a page each, and hard-edged scaling for pixel art.
- **Journal** with RSS, under any section name and address you like.
- **Links page** from one JSON file, a **contact page** instead of a guestbook, and a
  **webring** box.
- **Everything is optional.** A block with nothing to show isn't there: no projects, no
  webring, no buttons, no empty boxes.
- **SEO and feeds.** Canonical URLs, Open Graph and Twitter cards, a JSON-LD graph
  (WebSite, Person, WebPage, BlogPosting, CreativeWork, BreadcrumbList), a sitemap,
  `robots.txt` and `/llms.txt`.
- **Almost no JavaScript.** One small inline script, on the homepage only, runs the "Copy
  HTML" button.

## Requirements

Hugo 0.147.6 or newer, extended edition. The extended edition is needed for WebP images
before Hugo 0.153. The theme is tested on Hugo 0.147.6 and 0.152.2. Hugo 0.156 and 0.158
renamed two things the theme uses, and it switches to the new names there, but it hasn't been
run on those versions yet.

Hugo leaves raw HTML out of Markdown. To paste embed code, such as a video player, into a
page, set `unsafe = true` under `[markup.goldmark.renderer]` in your site's `hugo.toml`.

## Install

The theme's repository is <https://github.com/inhmedia/hugo-theme-dialup>.

**As a theme folder:** from your site's folder, run

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-dialup themes/dialup
```

If your site is in Git itself, use `git submodule add` in place of `git clone --depth 1`, so
your host gets the theme too. Then copy `themes/dialup/exampleSite/hugo.toml` over your site's
`hugo.toml` and edit it (see below).

**As a Hugo module**, which needs Go installed: run `hugo mod init example.org/my-site` in
your site's folder. Copy the same `hugo.toml` from the repository, delete its `theme` line,
and add this at the end:

```toml
[[module.imports]]
  path = "github.com/inhmedia/hugo-theme-dialup"
```

The config also names the demo's sharing image, its 88x31 button and one badge. Copy
`exampleSite/assets/` and `exampleSite/static/` too, or take those settings out until you
have your own.
Your name links to `/about/`, so add a `content/about.md` or change `params.author.url`.

To run the demo, clone the theme into a folder called `dialup`, the name the demo's config
looks for:

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-dialup dialup
cd dialup
hugo server --source exampleSite --themesDir ../..
```

## Configuration

Hugo only takes `[params]`, `[menus]` and `[outputFormats]` from a theme. These settings
have to be in your own site's config, and `exampleSite/hugo.toml` has all of them:

| Setting | Why the theme needs it |
| --- | --- |
| `enableRobotsTXT = true` | The theme writes `robots.txt` from its own template, with your sitemap address |
| `disableKinds = ["taxonomy", "term"]` | Tags are shown on posts and projects but have no pages of their own |
| `[outputs] home = ["html", "rss", "llms", "badge"]` | One RSS feed, `llms.txt`, and your button at `/88x31.svg`. Leave `badge` out if you don't set `ownBadge` |
| `[outputs] section = ["html"]` | No extra feeds for sections |
| `[outputFormats.rss] baseName = "rss"` | The feed is served at `/rss.xml` |

Site-wide settings are in `[params]`:

| Param | Used for |
| --- | --- |
| `tagline` | The line under the site's name |
| `description` | Meta description for pages that have none of their own |
| `mainSections` | The journal is the first section listed here (default `journal`) |
| `projectsSection` | The section holding your projects (default `projects`) |
| `homeUpdateCount`, `homePostCount` | Lines of What's new and journal posts on the homepage (6 and 4) |
| `author.name`, `author.email` | Your name, and an optional address shown on the contact page and in the sidebar |
| `author.url` | The page about you, marked up as your profile page (default `/about/`) |
| `author.sameAs` | Optional list of profile addresses for the structured data only |
| `social` | Optional profiles (`label`, `url`), shown in the sidebar and added to `sameAs` |
| `organization` | Optional (`name`, `url`, `logo`). Set it when a group, not a person, is the publisher |
| `defaultImage.src`, `defaultImage.alt` | Open Graph image for pages without their own, a file in `assets/` (1200×630) |
| `marquee.enabled`, `marquee.items` | The ticker: on or off, and how many entries it shows |
| `ownBadge` | Your own 88x31 button |
| `badges` | The wall of buttons in the footer |
| `webring` | Your ring (`name`, `blurb`, `home`, `prev`, `random`, `next`) |
| `credit` | The footer theme credit (see below) |

Masthead links are `[[menus.main]]` entries. Use `pageRef` for pages in your site and `url`
for anything else.

An entry whose `pageRef` has no page yet is left out, and the build log says so.

`params.locale` sets `<html lang>` and `og:locale`, on every Hugo version. Leave out Hugo's
own `languageCode`: Hugo 0.173 stops the build when it finds one. The theme's own wording
comes in English only: for a site in another language, set `defaultContentLanguage`
and put a translated copy of the theme's `i18n/en.toml` in your site's `i18n` folder, named
after your language.

`baseURL` must be your production address: canonical URLs, the sitemap, RSS and the "Link
to me" code all use it. A site at a sub-path works, but links you write inside Markdown
(`/journal/…`) are used as written, so include the sub-path in those yourself.

### What hides, and when

| Block | Shown when |
| --- | --- |
| What's new, and the ticker | `data/updates.json` has entries (and `marquee.enabled` isn't `false`) |
| Journal posts | the journal section has posts |
| Projects | the projects section has pages |
| Link to me | `ownBadge` is set |
| Webring | `webring` is set. A button without an address is left out |
| Elsewhere | `author.email` or `social` is set |
| Badge wall | `badges` is set |
| Links, contact and What's new pages | you create them (see [Content](#content)) |

### 88x31 buttons

```toml
[[params.badges]]
  tag = "RSS"               # optional, 2 to 4 characters, in a block on the left
  label = "JOURNAL"         # first line
  sublabel = "FEED"         # optional second line
  href = "/rss.xml"         # optional
  alt = "RSS feed"          # defaults to the two lines
  [params.badges.colors]
    bg = "web-silver"
    fg = "web-black"
    tagBg = "web-maroon"
    tagFg = "web-yellow"
```

- Colours are token names from `assets/css/tokens.css`. The sixteen HTML 3.2 colours are
  there as `web-black`, `web-navy`, `web-teal` and so on. OKLCH and hex values work too.
  `border`, `light` and `shade` set the edges.
- The built-in 5-pixel font covers `A–Z 0–9 . , ' ’ " ! ? - – + = : / & ( ) * × # @ % _ < > [ ]`.
  Lowercase letters are drawn as capitals.
- About 16 characters fit on a line, fewer with a tag. The build warns when text doesn't fit.
- To use a ready-made button, put the file in `static/badges/` and set
  `image = "/badges/friend.gif"`, plus `href` and `alt`.

**Your button as a PNG.** Hugo can draw the SVG but can't turn it into a PNG, and some
forums only take PNG or GIF. Build the site once, convert the SVG, and save it as
`assets/88x31.png`:

```sh
sips -s format png public/88x31.svg --out assets/88x31.png      # macOS
rsvg-convert public/88x31.svg -o assets/88x31.png               # Linux (librsvg)
```

The "Link to me" code then uses `/88x31.png`. Until the file exists it uses `/88x31.svg`,
and the build warns you. Convert it again whenever you change the button.

## Content

| Page | File | Front matter |
| --- | --- | --- |
| Home | `content/_index.md` | The body is the welcome text |
| Journal list | `content/journal/_index.md` | The body is the line under the heading |
| Journal post | `content/journal/*.md` | `title`, `date`, `lastmod`, `tags`, `image` + `imageAlt` |
| Projects grid | `content/projects/_index.md` | The body is the line under the heading |
| Project | `content/projects/<name>/index.md` | `title`, `description`, `year`, `image` + `imageAlt`, `pixelArt`, `link`, `order`, `tags` |
| Links | `content/links.md` | `layout: links`. The links are in `data/links.json` |
| What's new | `content/new.md` | `layout: new`. The entries are in `data/updates.json` |
| Contact | `content/contact.md` | `layout: contact` |
| Anything else | `content/about.md` | |

Every page also takes:

- `description`, which falls back to the first paragraph, then to the site's description.
- `heading`, when the H1 should differ from the `title` tag.
- `noindex: true`, which adds a robots tag and leaves the page out of the sitemap, RSS and
  `llms.txt`.
- `llms`, a note for the page's line in `llms.txt`. Those lines follow the pages' `weight`.
- `schemaType`, to replace the page's schema.org type.

Notes:

- Give each section an `_index.md`. Without one, Hugo makes up its title and adds an "s".
- `lastmod` prints "Updated" when it's later than `date`.
- Dates show the day you wrote, in your own time zone. A page without a date shows none.
- `tags` can be a list or a single word, and `year` a year or a range (`"2019-2021"`).
- A project's `link` is its own website. (Hugo keeps the name `url` for itself.)
- Projects sort by year, newest first, then by `order`, then by title.
- `pixelArt: true` publishes a project's image untouched and scales it with hard edges.
  Other images become WebP at the sizes the layout needs.
- `image` is a file beside the page or in `assets/`.

### Data files

`data/updates.json`, in any order. Links use Markdown. An entry with a future date stays
hidden until the first build after that date:

```json
[{ "date": "2026-12-12", "text": "New in the journal: [Make your own button](/journal/button/)." }]
```

`data/links.json`, shown in the order written:

```json
[{
  "id": "repair",
  "title": "Repair",
  "intro": "Optional.",
  "items": [{ "title": "Soldering", "url": "https://example.com/", "note": "Why it's here." }]
}]
```

`data/person.json` is optional. Its keys are added to your Person structured data:

```json
{ "jobTitle": "Technician", "knowsAbout": ["Old computers"] }
```

### Shortcodes

```go-html-template
{{< badge-row >}}
{{< badge label="CAPACITORS" sublabel="REPLACED" bg="web-teal" fg="web-white" >}}
{{< badge label="SOLDER" bg="web-olive" fg="web-white" >}}
{{< /badge-row >}}
```

`badge` takes the settings above, with the colours as parameters of their own (`bg`, `fg`,
`tagBg`, `tagFg`…). `linked=false` shows a button without its link.

## Using it for a blog at the root

The journal can have any name, and its posts can live anywhere. For posts at `/my-post/`
and the list at `/writing/`:

```toml
[permalinks.page]
  writing = "/:slug/"

[params]
  mainSections = ["writing"]
```

Put posts in `content/writing/`. The breadcrumbs, feed title and `llms.txt` use the title
in `content/writing/_index.md`. The other wording is in `i18n/en.toml`: copy the lines you
want to change into your site's own `i18n/en.toml`.

```toml
fromTheJournal = "Recent writing"
allJournal = "All writing"
theJournal = "All my writing"
moreJournal = "More writing"
```

## Adding your own sections

Two empty partials are there for you to replace. Copy one to the same path in your site:

| File | Where it appears |
| --- | --- |
| `layouts/_partials/hooks/home-before-whats-new.html` | The top of the homepage's main column, above What's new |
| `layouts/_partials/hooks/head-end.html` | The end of `<head>`, for analytics or verification tags |

Both get the current page as their context. For example, a list of client work:

```go-html-template
<section aria-labelledby="work">
<h2 id="work" class="section-head">Work with me</h2>
<div class="prose">{{ with site.GetPage "/work" }}{{ .Content }}{{ end }}</div>
</section>
```

## Customising tokens

Colours, fonts, spacing and motion are tokens in `assets/css/tokens.css`. Copy it to the
same path in your site and edit it there. The generated buttons follow it too.

- Colours are OKLCH. The main ones are `--color-paper`, `--color-ink`, `--color-link`,
  `--color-visited` and `--color-silver` (panels and buttons).
- Headings are Georgia and body text is Verdana, both already on almost every computer.
  Silkscreen, a pixel font, is used for the NEW chips and project labels. It's served from
  your own site.

The demo's project pictures, Open Graph image, Bench Ring button and favicon are demo art.
Replace them with your own: put your favicon at `static/favicon.svg`.

## Deployment

The build is fully static, so `public/` runs on any static host. Set `baseURL` first.

Build command `hugo`, output directory `public`. Cloudflare Pages, Netlify and Vercel each
read a `HUGO_VERSION` environment variable: set it to `0.152.2`, the version the theme is
tested with. All three serve `public/404.html` for missing pages.

## Removing the credit

Set `credit = false` under `[params]` to remove the "Theme: Dialup by PixelRaider" footer
link completely.

## License

MIT © 2026 PixelRaider (Ian Howells). See [LICENSE](./LICENSE). Silkscreen is under the SIL
Open Font License (see `static/fonts/`). The demo copy and demo art are yours to replace.
Wren Halvorsen and Wren's Bench are fictional.
