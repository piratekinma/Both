# Portfolio Authoring Guide

This site is intentionally editable without a build step. Most content lives in folders and `.txt` files.

## Customize Site Sections

The template starts with four main tabs:

```txt
Portfolio
Photography
Articles
About
```

These are only defaults. You can change sections according to your interests. For example, `Photography` can become `Sketchbook`, `Experiments`, `Gallery`, or `Photo Essays`. `Articles` can become `Writing`, `Notes`, `Tutorials`, `Process`, or `Research`.

For the no-code beginner path, keep the same filenames and only change the visible tab labels first:

- Edit the navigation text in `index.html`, `photography.html`, `articles.html`, `about.html`, and `sitemap.html`.
- Edit the page title in the `<title>` tag if you want the browser tab to match.
- Replace the content in the matching folders and config files.

For example, if you want `Articles` to become `Writing`, you can keep `articles.html` and `Articles/` as the file/folder names, but change the visible tab text from `Articles` to `Writing`.

Only rename files or folders after you are comfortable updating every link that points to them.

The `About` section is the easiest section to keep because it is already powered by profile and resume-style text files in `Config/`.

## Homepage Sections

The Portfolio page can contain two visual groups:

- `Client Websites` is optional and reads `Config/client-websites.txt`.
- `Portfolio Works` reads the project folders listed in `Config/projects.txt`.

Both use the same square thumbnail component and resize setting. Delete the content of `Config/client-websites.txt` to hide that entire section.

Edit the visible headings and descriptions in `index.html`. Edit the divider without touching JavaScript by changing these variables near the top of `CSS/indexstyle.css`:

```css
--portfolio-divider-color: var(--accent);
--portfolio-divider-thickness: 2px;
--portfolio-divider-spacing: 24px;
```

### Client Website Format

Use six fields separated by `---`:

```txt
Website name
---
Client Website
---
One-sentence context
---
https://client.example/
---
Resources/client-websites/client-name/thumbnail.jpg
---
Web Design, Development
```

### Selected Work

Put exact project folder names in `Config/selected-work.txt`, one per line. Those projects appear first in that order and receive a `Selected` marker. Every remaining project follows in the order from `Config/projects.txt`.

## Projects

To add a portfolio project:

1. Copy `Templates/Project Template/` into `Projects/`.
2. Rename the copied folder.
3. Edit these required files:
   - `description.txt`
   - `media.txt`
   - `stats.txt`
   - `categories.txt`
   - `card.txt`
4. Copy an existing project HTML page, rename it, and put that filename in `description.txt`.
5. Add the folder name to `Config/projects.txt`.

### `description.txt`

Use five sections separated by `---`:

```txt
Project Title
---
Project description
---
tag one, tag two
---
thumbnail image URL or local path
---
project-page.html
```

### `media.txt`

List one media URL or local path per line. A text line after a media URL becomes that media item's caption.

### `stats.txt`

Use one stat per line:

```txt
Role: UI/UX Designer
Timeline: 2025
Tools: Figma, Photoshop
```

### `categories.txt`

Use category slugs, one per line. Category labels and order live in `Config/categories.txt`.

### `card.txt`

Use a short type label on the first line and one sentence of context below it:

```txt
Case Study
A concise explanation that helps someone scan the grid quickly.
```

The card still works when this optional file is missing; it falls back to the project category and description.

## Photography

Photography is collection-based. The existing root collection lives in `Projects/Photography/`, and future collections can live in `Projects/Photography/Collections/`.

### Root Collection

- Add image files to `Projects/Photography/`.
- Add image filenames to `Projects/Photography/media.txt`.
- Edit `Projects/Photography/entry.txt` for the collection title, date, location, context, and captions.
- Keep `.` in `Projects/Photography/collections.txt` to show this root collection.

### New Photography Collection

1. Copy `Templates/Photography Collection Template/` into `Projects/Photography/Collections/`.
2. Rename the copied folder, for example `Campus Walk`.
3. Add full-size photos inside the copied folder.
4. Add optional thumbnail files with the same filenames inside `thumbs/`.
5. Edit `entry.txt` and `media.txt`.
6. Add the folder name to `Projects/Photography/collections.txt`.

`entry.txt` format:

```txt
Collection Title
---
Date
---
Location
---
Short context
---
filename.jpg: Caption text
another-file.jpg: Another caption
```

`media.txt` format:

```txt
filename.jpg
another-file.jpg
```

## Articles

Articles live in `Articles/`.

1. Copy `Templates/Article Template/` into `Articles/`.
2. Rename the copied folder.
3. Edit `article.txt`.
4. Add the folder name to `Config/articles.txt`.

`article.txt` format:

```txt
Article Title
---
Date
---
Short summary
---
Article body text
```

The article renderer supports simple text, `#` / `##` headings, `---` dividers, `**bold**`, and `*italic*`.

## Site Info

The quiet footer line comes from `Config/site.txt`. Keep it short, for example:

```txt
Last updated: July 2026
```

The sitemap page is `sitemap.html`; it reads the same project, photography, and article config files as the rest of the site.

## About/Profile

The About/Profile section is where visitors learn who is behind the work. Use it for your bio, tools, skills, education, experience, certificates, or activities.

Profile, summary, skills, software, and work/education content live in `Config/*.txt` files.

Optional key achievements live in `Config/achievements.txt`. Each item has a title and description separated from the next item by `---`:

```txt
Achievement title
A public-safe result, milestone, recognition, or measurable outcome.
---
```

Leave the file empty to hide the Key Achievements section.

## Search And AI Discoverability

The site includes these public discovery files:

- `robots.txt` points crawlers to the XML sitemap.
- `sitemap.xml` lists important pages and project pages.
- `llms.txt` gives AI tools a short Markdown overview of the site.
- HTML metadata gives each page a title, description, canonical URL, preview image, and structured data.

When you publish your own copy, replace `https://your-domain.example` with your real site URL everywhere it appears. Keep `llms.txt` short, factual, and public-safe.

Strong project descriptions help more than keyword lists. For each project, explain your role, the problem, the process, tools used, and the outcome or learning.

## Optional Validation

Before publishing, run:

```bash
node tools/validate-content.js
```

Known legacy missing-media warnings can be documented in `Config/validation-ignore.txt`.

The site still works without running this script; it is only a safety helper.

## Publishing

The site is static and GitHub Pages friendly. There is no required build command. Commit and push changes to the Pages branch.

When changing CSS or JavaScript, bump the matching `?v=` cache version in the HTML files that load it.
