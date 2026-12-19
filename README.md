# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/regression-output-in-r/" target="_blank">https://www.kingcopeland.com/regression-output-in-r/</a>.

## Develop in VS Code

With Docker running and the VS Code Dev Containers extension installed, open
this folder and run **Dev Containers: Reopen in Container** from the Command Palette.

- **View HTML** — Right-click `index.html` or another HTML file in the Explorer
  and choose **Show Preview** from Live Preview. You can view the existing
  tutorial while R packages install.
- **Use Codex** — Open the Codex sidebar or run `codex` in the container
  terminal and sign in when prompted.
- **Rebuild the tutorial** — The first `renv` restore can take several minutes.
  Once it finishes, run `sh render.sh` in the container terminal to replace
  `index.html`.

The container uses R 4.6.2 and Quarto 1.5.57. If the package restore is
interrupted, rerun `Rscript -e 'renv::restore(prompt = FALSE)'`.
