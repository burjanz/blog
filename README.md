# Investment Decisions blog

A static blog for GitHub Pages. GitHub builds it for you, so there is nothing to install.

## Put it online

1. Create a new public repository on GitHub. Name it `username.github.io` for a main site, or anything else for a project site.
2. Upload every file and folder from this project to the repository (drag and drop works in the browser).
3. Go to Settings, then Pages. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. Edit `_config.yml`: set `title` and `description`. If the site address is `username.github.io/repo-name`, set `baseurl: "/repo-name"` and `url: "https://username.github.io"`.

The site appears after a minute or two.

## Publish a new decision

In the `_posts` folder, add a file named `YYYY-MM-DD-short-title.md`, for example `2026-12-03-sold-example-corp.md`. In GitHub, use Add file, then Create new file. Start it with this header, then write in Markdown:

```
---
title: "Sold Example Corp"
decision: Sold
ticker: XMPL
size: Full position
---
```

`decision`, `ticker` and `size` are optional. Commit, and the post is live shortly after. The home page list and RSS feed update on their own.

Posts dated in the future stay hidden until that date.

To remove a post, delete its file. Delete `_posts/2026-11-27-sample-decision.md` before you start.

## Look and feel

All styling is in `assets/style.css`. The font is the reader’s system serif (Charter, Georgia as fallback), so nothing is loaded from other sites. The site follows light or dark mode automatically.
