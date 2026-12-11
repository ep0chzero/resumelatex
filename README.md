# Resume (`resumelatex`)

LaTeX source for Puneeth Raj's single-page technical resume, automatically compiled, validated, and published via GitHub Actions.

## Live Resume

- **View in Browser (GitHub Pages):** [Puneeth_Raj_Resume.pdf](https://ep0chzero.github.io/resumelatex/Puneeth_Raj_Resume.pdf) ([Pages index](https://ep0chzero.github.io/resumelatex/))
- **Direct Download (Latest Release):** [Puneeth_Raj_Resume.pdf](https://github.com/ep0chzero/resumelatex/releases/latest/download/Puneeth_Raj_Resume.pdf)
- **Portfolio Website:** [ep0chzero.github.io](https://ep0chzero.github.io/)

## Automated Pipeline

Pushes and pull requests to `main` modifying `main.tex` or `.github/workflows/build-resume.yml` trigger [Build and Publish Resume](.github/workflows/build-resume.yml):

1. Compiles `main.tex` with `pdflatex` (`xu-cheng/latex-action@v3`) using `-halt-on-error`.
2. Runs `chktex` diagnostics, verifies strict 1-page output with `pdfinfo`, and validates ATS text extractability (`pdftotext`) plus required section/contact checks.
3. On `main` pushes / manual runs, renames the output to `Puneeth_Raj_Resume.pdf`, deploys to GitHub Pages, and updates the rolling `latest` Git tag and GitHub Release asset.

## Building & Validating Locally

Requires a TeX Live distribution with `sourcesanspro`, `sourcecodepro`, `microtype`, `titlesec`, `enumitem`, `hyperref`, `latexmk`, and `poppler-utils`:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
pdfinfo main.pdf | grep Pages
pdftotext main.pdf -
```

Or with `pdflatex`:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

## License

[MIT](LICENSE)
