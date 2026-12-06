# Security Field Notes

> From alert to architecture — practical cyber security knowledge from someone who has worked as an analyst, engineer and architect.

**Read it here:** https://kuribohs.github.io/security-field-notes/

This repository is both a **knowledge base** and a **blog**:

| Section | Who it's for | What you'll find |
|---|---|---|
| **Fundamentals** | Everyone, beginners welcome | Core concepts every security person needs |
| **Analyst** | SOC / Blue Team | Triage, investigation, incident handling |
| **Engineer** | Security / Detection engineers | Detection as code, hardening, automation |
| **Architect** | Architects, leads, decision makers | Zero Trust, design trade-offs, programs |
| **Blog** | Everyone | Opinions, war stories (sanitized), lessons learned |

Every article carries a level badge: 🟢 Basics · 🟠 Intermediate · 🔴 Advanced.

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve        # → http://127.0.0.1:8000, live reload
```

## Write something new

- Knowledge article: copy `templates/article.md` into the right track folder and add it to `nav` in `mkdocs.yml`.
- Blog post: copy `templates/blog-post.md` to `docs/blog/posts/YYYY-MM-DD-slug.md` (no nav entry needed).
- Before publishing anything based on real work: run through the [Writing Guide](docs/about/writing-guide.md) sanitization checklist.

## Deployment

Every push to `main` builds the site with `mkdocs build --strict` and deploys it to GitHub Pages via
`.github/workflows/deploy.yml`. Pull requests are build-checked only.

One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## License

- Written content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Code snippets and configuration: MIT

See [LICENSE](LICENSE).
