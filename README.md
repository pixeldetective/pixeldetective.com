# pixeldetective.com

A tiny Hugo website for Khamosh Pathak. No theme, JavaScript, remote fonts, or npm dependencies. Ulysses-inspired Solarized Light appearance, using Menlo where installed and a system monospace fallback elsewhere. The warm light theme stays consistent regardless of system appearance. Blog templates and RSS are ready for later.

## Edit

- Bio: `content/_index.md`
- Publication links and small heading: `layouts/home.html`
- Colours and spacing: `static/style.css`
- Site title and description: `hugo.toml`

## Preview locally

Install Hugo (https://gohugo.io/installation/), then run `hugo server` in this folder. Open the printed localhost URL. Run `hugo --minify` for a production build in `public/`.

## Publish with GitHub Pages

1. Create a public GitHub repository, and upload this folder's contents, including `.github/workflows/pages.yml`. Use `main` as the default branch.
2. Under Settings > Pages, select **GitHub Actions** as the source. Run the Publish website workflow if the first push happened before enabling Pages.
3. Add `pixeldetective.com` under Pages > Custom domain. Follow GitHub's current DNS instructions at https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site . The repository already includes `static/CNAME` and the correct Hugo baseURL.
4. Enable Enforce HTTPS once GitHub has issued the certificate.

Before changing DNS, preserve any existing mail records. No DNS or GitHub changes have been made by this project.

## Add a blog later

Run `hugo new content posts/my-first-note.md`. Edit the generated Markdown, change `draft = true` to `draft = false`, and push. A Notes link appears on the homepage automatically when the first post is published. Posts live at `/posts/`, with an RSS feed at `/posts/index.xml`. Drafts do not appear in production.

## Link verification

SlashGear, Android Authority, and Zapier author pages were verified. The Lifehacker profile path is supported by a public post from Khamosh linking his own profile. Lifehacker and PCMag block the research tool; the PCMag author URL should be checked manually before launch.
