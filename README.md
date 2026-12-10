# Resume (`resumelatex`)

LaTeX source for Puneeth Raj's single-page technical resume, automatically compiled and published via GitHub Actions.

## Live Resume

- **View in Browser (GitHub Pages):** [Puneeth_Raj_Resume.pdf](https://ep0chzero.github.io/resumelatex/Puneeth_Raj_Resume.pdf) ([Pages index](https://ep0chzero.github.io/resumelatex/))
- **Direct Download (Latest Release):** [Puneeth_Raj_Resume.pdf](https://github.com/ep0chzero/resumelatex/releases/latest/download/Puneeth_Raj_Resume.pdf)
- **Portfolio Website:** [ep0chzero.github.io](https://ep0chzero.github.io/)

## Automated Pipeline

Pushes to `main` modifying `main.tex` or `.github/workflows/build-resume.yml` trigger [Build and Publish Resume](.github/workflows/build-resume.yml):

1. Compiles `main.tex` with `pdflatex` (`xu-cheng/latex-action@v3`).
2. Renames the output to `Puneeth_Raj_Resume.pdf` and deploys it to GitHub Pages.
3. Updates the rolling `latest` Git tag and GitHub Release asset.

## Building Locally

Requires a TeX Live distribution with `FiraSans`, `titlesec`, `enumitem`, `hyperref`, and `latexmk`:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Or with `pdflatex`:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

## License

[MIT](LICENSE)
