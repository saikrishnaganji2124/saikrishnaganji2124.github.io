# Saikrishna Ganji — AI Engineer Portfolio

Personal portfolio website for [Saikrishna Ganji](https://saikrishnaganji2124.github.io), an AI/ML engineer focused on Generative AI, agentic workflows, retrieval-augmented generation, and production software engineering.

The site presents Saikrishna’s experience, selected work, technical expertise, education, résumé, and contact information in a responsive single-page experience.

## Highlights

- Dark/light theme toggle with persisted visitor preference
- Responsive layout for desktop and mobile screens
- Accessible navigation, skip link, semantic sections, and reduced-motion support
- Animated particle background and polished portfolio interactions
- Featured work covering meeting intelligence and workflow automation
- Personal learning projects covering multi-agent systems and grounded RAG
- Downloadable résumé PDF
- Direct LinkedIn, email, and phone contact links
- GitHub Pages-ready static deployment with no build step

## Featured work

The portfolio’s main project is an AI-powered meeting intelligence platform that turns conversations into validated, searchable, and actionable work. It covers:

- Transcript capture and long-context processing
- LLM extraction of decisions, action items, owners, deadlines, and project context
- Confidence-based validation and duplicate detection
- Jira and OpenProject integrations
- Grounded retrieval over previous meetings
- Observability with Grafana, Loki, and Langfuse

The site also showcases a LangGraph multi-agent warehouse application and a support knowledge copilot using hybrid retrieval, BM25, reciprocal rank fusion, reranking, and verified citations.

## Technology

This is a framework-free static website built with:

- HTML5
- CSS3 and Sass source files
- Vanilla JavaScript
- Bootstrap and jQuery assets used by the original template and supporting components
- SVG favicon and locally stored image/resume assets

## Project structure

```text
.
├── index.html                 # Main portfolio page
├── about.html                 # Compatibility redirect to the About section
├── blog.html                  # Compatibility redirect to the Work section
├── contact.html               # Contact page
├── services.html              # Services page
├── work.html                  # Work page
├── work-single.html           # Individual work page
├── css/                       # Compiled styles and third-party CSS
├── js/                        # Portfolio behavior and supporting scripts
├── sass/                      # Sass source files
├── images/                    # Portfolio and template imagery
├── assets/                    # Résumé and other downloadable assets
└── favicon.svg                # Site favicon
```

## Run locally

Because the site is static, it can be opened directly in a browser. For a more accurate local preview, serve the directory with any static HTTP server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Deployment

The repository is configured as a GitHub Pages user site. Push changes to the configured publishing branch and GitHub Pages will serve the site at:

<https://saikrishnaganji2124.github.io>

Before publishing, verify that `index.html`, the `css/`, `js/`, `images/`, and `assets/` directories are included in the commit and that asset paths remain relative to the repository root.

## Customization

Most portfolio content is maintained directly in `index.html`. Update the styling in `css/portfolio.css` and the behavior in `js/portfolio.js`. Sass source files are available in `sass/` if the stylesheet is regenerated.

## Contact

- Email: [saikrishnaganji2124@gmail.com](mailto:saikrishnaganji2124@gmail.com)
- LinkedIn: [Saikrishna Ganji](https://www.linkedin.com/in/sai-krishna-ganji-265290228)
- Website: [saikrishnaganji2124.github.io](https://saikrishnaganji2124.github.io)

