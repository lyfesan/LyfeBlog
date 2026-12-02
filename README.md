# LyfeBlog

LyfeBlog is a personal blog built with [Hugo](https://gohugo.io/) and using 
[Blonde theme](https://github.com/opera7133/Blonde) as a base theme with slightly modifications for language localization. The default site is configured in English and Indonesian.

## Features

- Responsive layout with dark and light mode
- English and Indonesian language selector
- Search, archives, categories, tags, social links, and recent-post widgets
- Social sharing on posts
- Tailwind CSS styling

## Requirements

- Hugo 0.165.0 or later
- Node.js 22 or later
- npm

The theme runs Tailwind CSS through the local Node.js dependencies.

## Run locally

Install the JavaScript dependencies once:

```sh
npm install
```

Start Hugo's development server:

```sh
hugo server
```

Open <http://localhost:1313> in a browser. Hugo rebuilds the site when files
change.

## Create content

You can create a new content by adding markdown files under `content/`, or you can create new post using this command:

```sh
hugo new content content/posts/first-post.md
```

Hugo will create the file in the ```content/posts``` directory. The example content of the file will be like this:

```toml
+++
title = "My First Post"
date = 2026-11-15
draft = true
+++

Write your post here.
```

Set `draft = false` or run Hugo with `--buildDrafts` to preview draft posts.

## English and Indonesian content

English is the default language and uses the root URL. Indonesian pages use the
`/id/` URL prefix. To translate a page, keep its filename the same and add `.id`
before the file extension:

```text
content/about.md
content/about.id.md
content/posts/my-first-post.md
content/posts/my-first-post.id.md
```

For translated home pages, use `content/_index.md` and
`content/_index.id.md`. The header language selector links to a translation when
one exists; otherwise, it links to that language's home page.

Header menu labels are translated with the keys in `i18n/en.toml` and
`i18n/id.toml`. When adding a menu item, add its translation key to both files.
The archive and social widget headings, as well as the archive selector prompt,
use the same translation files.

## Customize the site

Most site settings are in `hugo.toml`:

- Update `baseURL`, `title`, and `[params]` for site metadata and appearance.
- Set `[params.author].name` to change the author name in the footer.
- Edit `[[params.social]]` entries to change social links and icons.
- Edit `[[menu.main]]` entries to change the header navigation.
- Adjust `params.widgets.widgets` to choose and order sidebar widgets.

The default sans-serif font is configured in
`themes/Blonde/assets/css/style.css` in its Tailwind `@theme` block. The theme's
SVG icons are in `themes/Blonde/assets/icons/`.

## Build

Generate the production site in `public/`:

```sh
hugo
```

Deploy the generated `public/` directory with your hosting provider.

## License

See [`LICENSE`](LICENSE) for the project license. The Blonde theme and its
bundled assets have their own licenses; see `themes/Blonde/README.md` and
`themes/Blonde/LICENSE`.
