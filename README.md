# Ionavel

Source of [ionavel.github.io](https://ionavel.github.io): offensive security research
(wireless, embedded, firmware, RFID) written up as full, reproducible posts.

![Preview](preview.png)

## How it's built

- [Hugo](https://gohugo.io) Extended ≥ 0.164 with the
  [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme as a git submodule.
- The look lives in this repo, on top of the theme: `assets/css/extended/` (colours, fonts,
  cards, callouts) and `layouts/` (home hero, list with tags, projects grid, render hooks for
  images, callouts and Mermaid).
- Posts are written in Obsidian and synced into `content/`; pushing to `main` builds and
  deploys to GitHub Pages through `.github/workflows/deploy.yml`.

## Run it locally

```bash
git clone --recurse-submodules https://github.com/Ionavel/ionavel.github.io.git
```

```bash
hugo server -M
```

## Tweaking the look

- Accent colour: `--accent` in `assets/css/extended/theme.css` (light and dark).
- Home headline, bio and the highlighted banner: `[params.homeInfoParams]` and
  `[params.homeBanner]` in `hugo.toml`.
- Projects: one folder per project in `content/projects/`, with `status`, `links` and `weight`
  in the front matter.
