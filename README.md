# Yogesh Belwal — personal portfolio

A lightweight portfolio with the theme **“From data to intelligence.”** It connects confirmed database technologies with clearly labeled AI exploration. The illustration is conceptual, not evidence of a delivered system.

The site uses plain HTML and CSS. There is no framework, package manager, build step, JavaScript, analytics, or external runtime dependency.

## Files

All paths below are relative to the repository root.

| File | Purpose |
| --- | --- |
| `index.html` | All page content, navigation, metadata, and the original accessible SVG workflow illustration. |
| `style.css` | Layout, responsive rules, keyboard focus, reduced-motion support, and design tokens (CSS custom properties). |
| `favicon.svg` | Original YB icon shown in browser tabs. |
| `README.md` | Editing, preview, and publishing instructions. Not part of the portfolio page. |

## Preview in VS Code

1. Open this repository folder in VS Code with **File > Open Folder**. This makes the website files available together in the Explorer sidebar.
2. Open `index.html` to edit the content and `style.css` to edit the appearance. Save your changes so the browser can read the latest version.
3. Right-click `index.html` in the Explorer and choose **Reveal in File Explorer** (Windows) or **Reveal in Finder** (macOS); on Linux, open the repository in your file manager. Double-click `index.html` to open it in your browser. This site needs no server or installation to preview.
4. Refresh the browser after saving. Resize the window and use the Tab key to check both small-screen layouts and keyboard navigation before publishing.

## Edit the introduction and expertise

- In `index.html`, find `<p class="introduction">` for the hero introduction, and `id="about"` for the first-person About section. Keep both based on confirmed facts.
- Find `id="database-platforms"` to edit the database technology list. Find `id="ai-exploration"` to edit exploration terms and explanations. Keep exploration separate from professional experience.
- The workflow is an inline SVG inside `<figure class="workflow">`. Update its visible labels, `<title>`, and `<desc>` together if its meaning changes. Ordinary links underneath it provide navigation without requiring interaction with the diagram.
- In `style.css`, the `:root` block defines colors, spacing, and typography. Check contrast after changing colors; coral is used decoratively rather than for small text.
- Update the page `<title>` and meta description in `index.html` when the focus changes. These help people identify the site in browser tabs and search results.

## Add verified content later

Only publish information you can support. Do not add empty sections, placeholder cards, invented outcomes, or inactive buttons.

### Experience, selected work, and writing

Add a `<section>` inside `<main>`, before Connect. Give it a unique ID, `class="section-space page-width"`, an `<h2>` heading with its own ID, and `aria-labelledby` pointing to that heading ID. Follow the existing About section as a simple structural example.

- **Experience** (`id="experience"`): include the verified role, organization, dates, and concise contributions. Keep this separate from personal projects and exploration.
- **Selected work** (`id="work"`): use an `<article>` and `<h3>` per project. Explain the problem, your contribution, the approach, and only supported outcomes. Label personal projects explicitly and link to evidence you are allowed to share.
- **Technical writing** (`id="writing"`): add descriptive article links, brief summaries, and accurate publication dates if supplied.

For each populated section, add an ordinary link inside `<nav aria-label="Main navigation">`, such as `<a href="#work">Selected work</a>`. The `href` must match the section ID exactly. Recheck the header at 320px after adding links; allow it to wrap or stack when necessary.

### Resume and LinkedIn

**A resume uploaded to this public repository will be public, including in Git history. Redact private information before uploading it.** Remove home addresses, private contact details, and confidential employer or customer information. Deleting the file later does not remove its past versions.

When a redacted resume is ready, create an `assets` folder, add the PDF there, and add a real link such as `<a href="./assets/yogesh-belwal-resume.pdf">View resume (PDF)</a>` in the hero or Connect section. A normal PDF link also works on devices that preview rather than download PDFs.

Add LinkedIn only after its real profile URL is supplied. Use a descriptive ordinary link in Connect. Never publish placeholder destinations.

### Optional photograph

With permission to publish the photo, save an optimized image in `assets` and add it to About, for example `<img src="./assets/yogesh-belwal.webp" alt="Yogesh Belwal" width="480" height="480">`. Set width and height to the image’s actual dimensions, and add `max-width: 100%; height: auto;` in the stylesheet so it fits narrow screens. Do not add an image element until the real file exists.

## Publish with GitHub Pages

1. **Review and merge the pull request into `main` first.** A pull request proposes changes; the public site does not receive this version until those changes reach the publishing branch.
2. In the GitHub repository, open **Settings > Pages**. This is where GitHub selects the source files for the public site.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **main**, choose **/ (root)**, and click **Save**. This publishes the root `index.html`; no custom workflow or build command is needed.
4. Wait **up to 10 minutes**. Check the Pages deployment in the repository’s **Actions** tab for its actual result, then visit <https://yobelwal.github.io/> and refresh to verify the changes.

Keep asset paths relative (`./style.css`, `./assets/...`) and match filename capitalization. This helps both local previews and GitHub Pages find the right files.

## Review checklist

- Check 320px mobile, tablet, and desktop widths for readable text and no sideways scrolling.
- Tab through links: the skip link and every focused link should be visible. Check all section links and GitHub destinations.
- Disable JavaScript: all content, navigation, and the conceptual illustration should still work.
- Enable your device’s reduced-motion preference: scrolling should be immediate and transitions disabled.
- Check the browser console and Network panel for errors or missing files.
- Recheck content accuracy, color contrast, and public-file privacy before merging.
