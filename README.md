<div align="center">
  <a href="https://subtlesayak.github.io/">
    <img src="Resources/placeholders/profile.svg" width="112" height="112" alt="Portfolio profile placeholder">
  </a>

  <h1>Portfolio Template</h1>

  <p><strong>A simple portfolio for design, photography, writing, and everything in between.</strong></p>
  <p>Edit text files, replace images, publish with GitHub Pages. No framework or build step required.</p>

  <p>
    <a href="https://subtlesayak.github.io/"><img src="https://img.shields.io/badge/Live_example-View-a76b00?style=for-the-badge&logo=githubpages&logoColor=ffffff&labelColor=171717" alt="View a finished portfolio made from this template"></a>
    <a href="https://github.com/subtlesayak/portfolio-template/fork"><img src="https://img.shields.io/badge/Fork_this_repo-Create_a_copy-4d4d4d?style=for-the-badge&logo=github&logoColor=ffffff&labelColor=171717" alt="Fork the portfolio template"></a>
    <a href="https://github.com/subtlesayak/portfolio-template/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/Download-ZIP-2f855a?style=for-the-badge&labelColor=171717" alt="Download the template as a ZIP file"></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=171717" alt="JavaScript">
    <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="Ready for GitHub Pages">
    <img src="https://img.shields.io/badge/Build_step-None-2f855a?style=flat-square" alt="No build step">
  </p>

  <p>
    <a href="https://github.com/subtlesayak/portfolio-template/commits/main"><img src="https://img.shields.io/github/last-commit/subtlesayak/portfolio-template?style=flat-square&label=Updated&color=a76b00" alt="Date of the latest template update"></a>
    <a href="https://github.com/subtlesayak/portfolio-template"><img src="https://img.shields.io/github/repo-size/subtlesayak/portfolio-template?style=flat-square&label=Template%20size&color=171717" alt="Template repository size"></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/subtlesayak/portfolio-template?style=flat-square&color=edb049" alt="MIT license"></a>
  </p>
</div>

---

## About This Template

This is a clean personal-site starter for people who do not want to learn a heavy framework before showing their work. Most edits happen in text files and folders, so you can focus on content instead of tooling.

Use it for design work, photography, writing, student projects, experiments, or any mix of sections that fits your interests. The [live portfolio](https://subtlesayak.github.io/) shows one finished interpretation with personal content and extra sections; replace all of that content with your own.

The template follows the plain-file idea from [`artofpilgrim/portfolio-template`](https://github.com/artofpilgrim/portfolio-template): HTML, CSS, JavaScript, folders, and text files. You do not need React, a database, package installation, or a production build command.

> One structure, many possible portfolios. Keep only the sections that help tell your story.

## Start Here

| I want to... | Go to... |
| --- | --- |
| See a finished version | [Live example](https://subtlesayak.github.io/) |
| Create my own copy | [Quick Start](#quick-start) |
| Replace the example content | [Your First Edits](#your-first-edits) |
| Add work | [Project](#add-a-project), [Photography](#add-photography), or [Article](#add-an-article) |
| Understand every content file | [AUTHORING.md](AUTHORING.md) |
| Check privacy before publishing | [SECURITY-CHECKLIST.md](SECURITY-CHECKLIST.md) |

## What You Get

- A portfolio grid on `index.html`.
- An optional Client Websites block that uses the same thumbnails as the portfolio grid.
- A configurable Portfolio Works heading and a prominent, code-editable section divider.
- Optional Selected markers and ordering for the work you want visitors to see first.
- A reusable project detail page for each project folder.
- A Photography tab for event or collection-style photo galleries.
- An Articles tab for simple writing or process notes.
- An About page that reads your summary, key achievements, skills, software, education, and experience from text files.
- Auto, dark, and light theme control.
- Thumbnail size controls on portfolio and photography grids.
- An optional region-based e-ink refresh on page load, navigation, and interactive clicks.
- A sitemap page.
- GEO/SEO starter files: `robots.txt`, `sitemap.xml`, `llms.txt`, metadata tags, and a checklist.
- Starter folders you can copy instead of building from nothing.
- A local validation script that catches missing files before you publish.

## Quick Start

If GitHub is new to you, take this one step at a time. You can make a working portfolio by editing only `.txt` files and replacing images.

1. Sign in to GitHub.
2. [Fork this repository](https://github.com/subtlesayak/portfolio-template/fork), or [download the ZIP](https://github.com/subtlesayak/portfolio-template/archive/refs/heads/main.zip) and upload its contents to a new repository.
3. Name the destination repository `<your-username>.github.io`, replacing the placeholder with your exact GitHub username.
4. Keep the repository public if you use GitHub Free.
5. Edit the text files in `Config/`.
6. Replace the example content in `Projects/`, `Articles/`, and `Resources/`.
7. Open repository `Settings`, then `Pages`.
8. Choose `Deploy from a branch`, select `main` and `/root`, then save.
9. Visit `https://<your-username>.github.io/` after GitHub finishes publishing.

> [!IMPORTANT]
> The exact `<your-username>.github.io` repository name lets this template's existing root-level paths work without code changes. A differently named project repository requires path adjustments before its Pages site will render correctly.

## Your First Edits

Start with these files in this order. You can ignore the CSS and JavaScript until the content is yours.

| What you are changing | Where to edit |
| --- | --- |
| Name, role, location, intro, social links, resume | `Config/userinformation.txt` |
| Short About paragraph | `Config/summary.txt` |
| Software and skills | `Config/software.txt` and `Config/skills.txt` |
| Experience, education, projects, certificates | `Config/productions.txt` |
| Key achievements | `Config/achievements.txt` |
| Client websites | `Config/client-websites.txt` |
| Project order | `Config/projects.txt` |
| Best-work order and Selected markers | `Config/selected-work.txt` |
| Article list | `Config/articles.txt` |
| Quiet update date | `Config/site.txt` |
| Search and AI metadata | `GEO-CHECKLIST.md` |

After those edits, replace the profile image, project thumbnails, project media, and photography files. Run the validator before publishing.

## Choose Your Sections

The default sections are:

```txt
Portfolio     your main project grid
Photography   optional photo galleries or visual collections
Articles      optional writing, notes, tutorials, or process posts
About         your profile, skills, education, and experience
```

Think of `Photography` and `Articles` as examples, not rules. Change them to match your interests.

Examples:

```txt
Designer:     Portfolio, Photography, Articles, About
Photographer: Portfolio, Photo Essays, Gear Notes, About
Developer:    Projects, Experiments, Writing, About
Student:      Work, Class Projects, Sketchbook, About
Artist:       Gallery, Process, Exhibitions, About
```

Beginner-safe way to customize sections:

1. Keep the file names the same at first.
2. Change the visible tab text in the navigation.
3. Replace the content in the matching folders and text files.
4. Only rename files like `articles.html` or `photography.html` after you are comfortable updating links.

The About section is usually worth keeping. It helps visitors understand who you are, what you do, what tools you use, and how to contact you.

## Folder Map

```txt
Config/                         Your profile, project list, about text, articles list, site text
Projects/                       One folder per portfolio project
Projects/Photography/           Main photography collection
Projects/Photography/Collections/ Optional extra photography collections
Articles/                       One folder per article
Resources/                      Favicon and shared placeholder assets
Templates/                      Folders to copy when adding new work
CSS/                            Styling files
JS/                             Browser scripts that read your text files
tools/validate-content.js       Optional local checker
index.html                      Portfolio page
photography.html                Photography page
articles.html                   Articles page
about.html                      About page
sitemap.html                    Simple sitemap
```

## Edit Your Profile

Open `Config/userinformation.txt`.

The first lines mean:

```txt
/Resources/placeholders/profile.svg       profile image path
Your Name                                 your displayed name
Your Role @ Studio or Company             your role/title
Your City, Country                        your location
A short one-line intro...                 optional intro sentence
https://github.com/your-username          social link
https://www.linkedin.com/in/your-username social link
your.email@example.com                    email link
```

Rules:

- Keep the first four lines in the same order.
- The intro line is optional, but useful.
- Social links can be removed or reordered.
- Email addresses automatically become email buttons.
- A PDF resume can be added later with a line like `resume:/Resources/resume/resume.pdf`.

Before adding a resume PDF, read `SECURITY-CHECKLIST.md`.

## Edit The About Page

The About page is your profile section. Use it for the short story behind the work: who you are, what you make, what you are learning, and what kind of work you want next.

The About page uses these files:

```txt
Config/summary.txt          one paragraph about you
Config/achievements.txt     optional achievement title and description blocks
Config/software.txt         one software/tool per line
Config/skills.txt           one skill per line
Config/productions.txt      experience, education, projects, certificates
Config/recommendations.txt  optional recommendations
```

If you do not have recommendations yet, leave `Config/recommendations.txt` empty.

Each item in `Config/achievements.txt` uses a title and description:

```txt
Achievement title
A concise result, recognition, milestone, or measurable improvement.
---
```

Leave the file empty to hide Key Achievements completely.

Each card in `Config/productions.txt` uses five parts:

```txt
Role, degree, project group, or activity title
Company, school, or organization
Date and location
Resources/work-experience/your-folder/logo.png
A short description. Add more lines when needed.
---
```

The `---` line starts the next card. Keep every image path on the fourth line of its card. Logos can have different proportions; the site places them inside one consistent image frame. For best results, use a clear square or landscape PNG/JPG with a little breathing room around the mark.

## Add Client Websites

Client websites appear above Portfolio Works and use the same thumbnail component, hover treatment, and resize control as your other work. Open `Config/client-websites.txt` and add one six-part block per website:

```txt
Website name
---
Client Website
---
One sentence describing what you designed or built.
---
https://client.example/
---
Resources/client-websites/client-name/thumbnail.jpg
---
Web Design, Development, Brand System
```

Keep the separators exactly as shown. Use an `https://` URL. The image can be a local screenshot or another image URL. Delete all entry text while keeping the file to hide the Client Websites section.

The heading and description are plain text in `index.html`. The divider is controlled near the top of `CSS/indexstyle.css`:

```css
--portfolio-divider-color: var(--accent);
--portfolio-divider-thickness: 2px;
--portfolio-divider-spacing: 24px;
```

## Add A Project

The easiest beginner workflow is copy, rename, edit.

1. Copy `Templates/Project Template/`.
2. Paste it inside `Projects/`.
3. Rename the copied folder, for example `My Poster Project`.
4. Copy an existing project HTML file, such as `Projects/Example Project/template-project.html`.
5. Put that copied HTML file inside your new project folder.
6. Rename the HTML file, for example `my-poster-project.html`.
7. Edit your new folder's `description.txt`.
8. Edit your new folder's `media.txt`.
9. Edit your new folder's `stats.txt`.
10. Edit your new folder's `categories.txt`.
11. Edit `card.txt` with a short label and one-line context.
12. Open `Config/projects.txt` and add the exact folder name on its own line.

### Project `description.txt`

Use exactly five sections separated by `---`:

```txt
Project Title
---
Short project description.
---
Figma, Photoshop, Branding
---
Projects/My Poster Project/thumbnail.jpg
---
my-poster-project.html
```

Important:

- The folder name in `Config/projects.txt` must match the folder name exactly.
- The HTML filename in `description.txt` must match the real HTML file exactly.
- The thumbnail path is used on the portfolio grid.

### Project `media.txt`

Use one media item per line:

```txt
image-one.jpg
Caption for image one.

image-two.jpg
Caption for image two.
```

Supported project media:

- Local images: `jpg`, `jpeg`, `png`, `gif`, `webp`, `svg`, `avif`
- Videos: `mp4`, `webm`
- YouTube links
- Sketchfab links
- Before/after image pairs separated by ` // `

Example before/after line:

```txt
before.jpg // after.jpg
```

### Project `stats.txt`

Stats are simple label/value lines:

```txt
Role: Designer
Timeline: 2026
Tools: Figma, Photoshop
Collaborators: Your team
```

### Project `categories.txt`

Add one category slug per line:

```txt
uiux
branding
```

Category names and descriptions live in `Config/categories.txt`.

### Project `card.txt`

The first line is a short label. The remaining text is the one-line context shown on hover:

```txt
Case Study
A mobile service redesign focused on faster, clearer trip planning.
```

Good labels include `Case Study`, `Tool`, `Visual Study`, `Website`, and `Experiment`. If `card.txt` is missing, the site creates sensible fallback copy from the project description and categories.

### Choose Selected Work

Open `Config/selected-work.txt` and list the exact project folder names you want first. Their order in this file becomes their order at the beginning of the grid, and each receives a small `Selected` marker.

```txt
My Strongest Project
Another Featured Project
```

Projects not listed here still appear afterward in the order from `Config/projects.txt`. Leave the file empty when you do not want to curate a separate selected group.

## Add Photography

The main photography collection lives in `Projects/Photography/`.

To add photos to the starter collection:

1. Put image files inside `Projects/Photography/`.
2. Add each filename to `Projects/Photography/media.txt`.
3. Edit `Projects/Photography/entry.txt`.
4. Optional: add smaller thumbnail files with the same filenames inside `Projects/Photography/thumbs/`.

### Add A Separate Photography Collection

Use this when you want one folder per event, trip, shoot, or client.

1. Copy `Templates/Photography Collection Template/`.
2. Paste it inside `Projects/Photography/Collections/`.
3. Rename the copied folder, for example `Street Walk`.
4. Put photos inside that folder.
5. Put optional thumbnails inside that folder's `thumbs/` folder.
6. Edit that folder's `entry.txt` and `media.txt`.
7. Add the folder name to `Projects/Photography/collections.txt`.

Keep the line `.` in `collections.txt` if you still want the root `Projects/Photography/` collection to appear.

## Add An Article

1. Copy `Templates/Article Template/`.
2. Paste it inside `Articles/`.
3. Rename the folder, for example `My First Article`.
4. Edit `Articles/My First Article/article.txt`.
5. Add `My First Article` to `Config/articles.txt`.

Article files use four sections:

```txt
Article Title
---
Month Year
---
Short summary shown on the card.
---
Article body goes here.
```

Article body supports simple formatting:

```txt
# Big Heading
## Smaller Heading
**bold text**
*italic text*
---
```

## Change The Last Updated Line

Open `Config/site.txt` and edit the line:

```txt
Last updated: Month Year
```

This appears quietly near the bottom of the site with a sitemap link.

## Preview Locally

If you have Python installed, run this from the project folder:

```bash
python -m http.server 8000
```

Then open:

```txt
http://localhost:8000
```

If you use VS Code, the Live Server extension is also fine.

Do not judge the site by double-clicking `index.html`; some browsers block local `fetch()` calls from plain files.

## Validate Before Publishing

If you have Node.js installed, run:

```bash
node tools/validate-content.js
```

This checks for common mistakes:

- Missing config files.
- Invalid or missing starter config for client websites, selected work, or achievements.
- Missing project `description.txt`, `media.txt`, or `stats.txt`.
- Broken local image/media references.
- Incorrect `---` section counts.
- Missing photography collection files.
- Missing article files.

If the validator passes, you will see:

```txt
Content validation passed.
```

## Make The Site Easier For Search And AI Tools To Understand

This template includes a small Generative Engine Optimization starter kit. Open `GEO-CHECKLIST.md` before publishing.

At minimum, replace `https://your-domain.example` with your real GitHub Pages URL in `robots.txt`, `sitemap.xml`, `llms.txt`, and the HTML metadata. Also update page descriptions so they describe your real work.

The goal is simple: make your public pages, projects, and About section easier for search engines and AI tools to understand without changing the visual design.

## Fill In The GitHub About Box

The small About box on the right side of your GitHub repository helps people understand the project before opening the README.

1. Open your repository on GitHub.
2. Find the About box near the top-right of the repository page.
3. Click its gear icon.
4. Add a short description, such as `A simple portfolio built with HTML, CSS, JavaScript, folders, and editable text files.`
5. Add your live GitHub Pages URL as the website.
6. Add a few topics, such as `portfolio`, `portfolio-template`, `github-pages`, `static-site`, and your field.
7. Save changes.

Do not put private contact details in the repository description. Anything in the About box is public.

## Publish With GitHub Pages

1. Push your repository to GitHub.
2. Go to repository `Settings`.
3. Open `Pages`.
4. Choose `Deploy from a branch`.
5. Choose branch `main` and folder `/root`.
6. Save.
7. Wait for GitHub to build the site.
8. Open the URL GitHub gives you.

If changes do not show instantly, wait a minute and refresh.

GitHub Free supports Pages from public repositories. GitHub Pro, Team, and Enterprise plans can also publish from private repositories; the resulting Pages site is still public by default. See [GitHub's current Pages availability documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) before changing repository visibility.

Never treat repository privacy as protection for content that the published website can display.

## Before You Commit

Read `SECURITY-CHECKLIST.md` before publishing. The short version:

- Do not commit private resumes unless you really want them public.
- Do not commit ID documents, invoices, contracts, or client-confidential work.
- Do not commit `.env` files, API keys, passwords, private keys, or tokens.
- Check your photos for location metadata if privacy matters.
- Replace all placeholder links and email addresses.

## Credits

This template was adapted from the plain-file workflow of [`artofpilgrim/portfolio-template`](https://github.com/artofpilgrim/portfolio-template), with extra beginner documentation, client websites, selected-work curation, key achievements, photography collections, articles, theme controls, a sitemap, discovery metadata, and validation helpers.

## License

Released under the [MIT License](LICENSE).
