# Course Credit Calculator

A browser-based tracker for taken and planned course credits. Open `index.html`
in a browser to use it locally. No installation or build step is required.

Use **Save selection** to download your choices as JSON and **Load selection**
to restore them. `sample_selection.json` provides an example.

## Publish on GitHub Pages

1. Make sure the repository is available at
   <https://github.com/hartmaj2/credit-checker> and your Git credentials have
   permission to push to it.
2. In [Settings → Pages](https://github.com/hartmaj2/credit-checker/settings/pages),
   select **GitHub Actions** under **Build and deployment → Source**.
3. Commit and push `.github/workflows/pages.yml` and this README to `main`:

   ```sh
   git add .github/workflows/pages.yml README.md
   git commit -m "Set up GitHub Pages deployment"
   git push origin main
   ```

4. Wait for **Deploy to GitHub Pages** to finish in the repository's
   [Actions tab](https://github.com/hartmaj2/credit-checker/actions).

The site will be available at <https://hartmaj2.github.io/credit-checker/>.
Future pushes to `main` publish automatically. You can also deploy manually
using **Run workflow** in the Actions tab.

The workflow publishes `index.html` and `sample_selection.json`. If you add
images, stylesheets, scripts, or other site assets later, include them in the
workflow's **Prepare site** step.

See [GitHub's Pages workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
for more details.
