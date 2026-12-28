# BIOL 209/309: The Genome Project — course website

Live site: https://myco-bradshaw.github.io/BIOL209/

This is a [GitHub Pages](https://pages.github.com) site built with the
[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme. Every page is a Markdown (`.md`) file.
When you change a file on the `main` branch, GitHub Actions rebuilds the site in a few minutes.

| File / folder | What it is |
|---|---|
| `index.md` | Home page (course information) |
| `_tabs/syllabus.md` | Full syllabus |
| `_tabs/schedule.md` | Week-by-week schedule table (links to tutorials and slides) |
| `_tabs/cheatsheets.md` | Links to cheatsheets and the mamba command table |
| `_tabs/cluster.md` | How the cluster works and the SLURM reference. Its numbers and diagram come from `_data/cluster.yml` |
| `_tabs/vpn.md` | Clark VPN setup and login page (diagram in `_includes/vpn-diagram.html`) |
| `_tabs/data.md` | Where the course data is on the cluster |
| `_tabs/data-formats.md` | Crash course on genomics file formats (diagrams in `_includes/formats-map.html` and `_includes/contig-scaffold-diagram.html`) |
| `_posts/` | One Markdown file per weekly lab tutorial, named `YYYY-MM-DD-title.md` |
| `_drafts/` | Labs kept for later that don't show on the site, such as the DNA extraction wet lab. To bring one back, move it to `_posts/`, put its date at the start of the file name, and link it from the schedule |
| `.github/workflows/pages-deploy.yml` | Builds and publishes the site (no need to edit) |
| `slides/` | Lecture slide PDFs |
| `_config.yml` | Site title, theme and settings |

Highlighted text like <mark>[Building/room]</mark> marks a placeholder still to fill in.
Notes to the instructor sit between `{% comment %}` and `{% endcomment %}` in `_tabs/syllabus.md` and don't show on the site.

## Quick edit
Open any `.md` file on GitHub, click the pencil icon, make your change, and click
**Commit changes**. Tutorial pages on the live site also have an "Edit" link at the bottom.

## Password protection
Every page is encrypted with [StatiCrypt](https://github.com/robinmoisson/staticrypt) during the build.
Students enter the course password once per device ("Remember me" lasts 120 days).

- **Set or change the password:** Settings → Secrets and variables → Actions → `STATICRYPT_PASSWORD`,
  then re-run the "Build and Deploy" workflow from the Actions tab.
- **Not protected:** files in `slides/` (PDFs) can be opened by anyone who has the exact link, and
  because this repository is public, its Markdown source is readable on GitHub.
- Site search is turned off, because the search index would otherwise expose page text.
