# Violin and viola lineage explorer

An interactive explorer of documented teacher–pupil links among classical violinists and violists, from Corelli to the present. Type two names to see the shortest chain between them, or add someone new by naming their teachers.

- `index.html` – the whole site (one self-contained page)
- `paper/` – the accompanying paper (PDF, LaTeX source and BibTeX bibliography)

## Deploy with GitHub Pages

1. Push this repository to GitHub (branch `main`).
2. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`.

### Keeping the site private

A private *repository* does not make the *site* private. Restricting a Pages site to people with read access to the repository requires an organization on GitHub Enterprise Cloud: in that case, under **Settings → Pages → Visibility**, choose **Private**. On other plans the published site is public, even if the repository is private.

People added with the explorer's "add teachers" form are stored only in each visitor's own browser.
