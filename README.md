# Gerges Emad — AI Engineer Portfolio

A responsive personal portfolio website presenting **Gerges Emad's** work, technical interests, education, experience, and contact information in Artificial Intelligence.

> Live site: `https://gerges-ml.github.io/ai-engineer-portfolio/` *(available after publishing; update this URL if the repository name or GitHub username is different)*

## Overview

The portfolio is designed as a polished, dark-themed AI/technology experience with a purple-to-cyan visual identity. It introduces the portfolio owner and provides a focused view of selected work across computer vision, machine learning, natural language processing, and generative AI.

## Features

- Responsive layout for desktop, tablet, and mobile screens.
- Dark visual theme with gradient accents and subtle motion.
- Sections for introduction, about, selected projects, technical skills, experience, education, certificates, and contact.
- Downloadable CV embedded in the page.
- Project links to selected GitHub repositories.
- Copy-email interaction and a lightweight, rule-based portfolio Q&A assistant.
- Search/social preview metadata and structured person data.
- No build step or package installation required.

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts (Outfit and Caveat)

## Project Structure

```text
ai-engineer-portfolio/
├── index.html       # Complete website (styles and scripts are included)
├── README.md        # Project documentation
├── .nojekyll        # Prevents GitHub Pages from processing the site with Jekyll
└── .gitignore       # Common local/editor files to exclude
```

## Run Locally

Because this is a static website, you can open `index.html` directly in a browser.

For a local development server, run one of the following from the project directory:

```bash
# Python 3
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy with GitHub Pages

1. Create a **public** repository on GitHub (for example, `ai-engineer-portfolio`).
2. Upload the contents of this project folder to the repository root. Make sure `index.html` is at the root level.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to finish publishing. The site URL will appear in the Pages settings.

For a repository named `ai-engineer-portfolio`, the URL format is:

```text
https://GERGES-ML.github.io/ai-engineer-portfolio/
```

Replace the username/repository in the URL if you choose different names.

## Before Publishing

Please review the personal information and links in `index.html` before making the repository public:

- Confirm the name, email address, phone number, location, education, GPA, dates, and experience details.
- Confirm that every project description accurately reflects your contribution and that linked repositories are public and up to date.
- Confirm certificate links and the embedded CV are current.
- Add or update your LinkedIn profile URL if you want it displayed; do not leave a placeholder.
- The built-in portfolio assistant currently uses predefined JavaScript responses. It is **not** connected to an AI model or external API.
- Do not add passwords, API keys, access tokens, or other secrets to this public repository.

## Customization

Most content and styling are contained in `index.html`. Edit the text, project links, colors, and contact details there. The main color variables are defined near the beginning of the `<style>` block in `:root`.

## License

No open-source license is included. Unless the owner adds a license, the source remains subject to the default copyright rules.
