# Writing Guide

House rules for this site — mostly a reminder to myself, but also useful for anyone contributing.

## Article structure

1. **Level badge + reading time** directly under the title.
2. **One-paragraph hook:** what problem does this solve, why should the reader care?
3. **Concept** → **practice** → **pitfalls** → **takeaways**.
4. **A diagram** where it helps (Mermaid is built in).
5. **Further reading** with primary sources (standards, docs, papers), not other blogs.

Templates are in the repository under `templates/`.

## Level badges

```html
<span class="lvl lvl-1">BASICS</span>
<span class="lvl lvl-2">INTERMEDIATE</span>
<span class="lvl lvl-3">ADVANCED</span>
```

## Style

- Write for a smart colleague from a neighbouring team.
- Explain every acronym on first use.
- Prefer concrete examples over abstract statements.
- Opinions are welcome — label them as opinions.
- UTC timestamps in all examples.

## Sanitization checklist { #sanitization }

Run through this **before publishing anything based on real work**:

- [ ] No employer, customer or partner names (unless already public and approved)
- [ ] No internal hostnames, domains, IP ranges, tenant IDs, user names or email addresses
- [ ] No screenshots with internal data — redact or recreate with lab data
- [ ] No details that reveal **unfixed** weaknesses in a real environment
- [ ] Incident timelines altered enough that the incident can't be identified
- [ ] Tool configurations generalized (no exact thresholds or exclusions from production)
- [ ] Check your employment contract and any NDA / confidentiality obligations
- [ ] If in doubt: ask your manager or leave it out

!!! danger "Detection exclusions are sensitive"
    Publishing your exact production exclusions or thresholds tells attackers how to stay under the radar.
    Share the *approach*, not the values.

## Using the templates

| Content | Template | Goes to |
|---|---|---|
| Knowledge article | `templates/article.md` | `docs/<track>/<slug>.md` + entry in `mkdocs.yml` nav |
| Blog post | `templates/blog-post.md` | `docs/blog/posts/YYYY-MM-DD-<slug>.md` |
