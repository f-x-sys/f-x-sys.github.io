<<<<<<< HEAD
# f-x-sys.github.io
A single-page GitHub Pages portfolio focused on allocating limited calling capacity for a term-deposit campaign. The case study follows Situation, Task, Action, and Result, with a customer insight chart, one interactive campaign simulator, and a marginal returns chart.


=======
# François-Xavier Charbonneau | Analytics Portfolio

A single-page GitHub Pages portfolio focused on allocating limited calling capacity for a term-deposit campaign. The case study follows Situation, Task, Action, and Result, with a customer insight chart, one interactive campaign simulator, and a marginal returns chart.

## Local preview

Open `index.html` in a current browser. The page is self-contained. For an optional local server, run `python -m http.server 8000` in the folder and visit [localhost:8000](http://localhost:8000).

## Evidence and scenario math

- Customer subscription rates by previous campaign outcome come from exploratory analysis on the notebook's training data. The overall reference rate comes from the full dataset.
- Historical subscriber counts at 100, 250, 500, and 1,000 contacts come from the standalone project's `outputs/top_k_results.csv`. Marginal counts are differences between successive tested budgets.
- Expected subscribers under uniform random selection equal contact capacity × 1,058 ÷ 9,043. Calculations use the exact expectation before rounding display values.
- The simulator starts with 500 contacts, a hypothetical CAD $5 cost per contact, and a hypothetical CAD $100 contribution per subscription. Net contribution equals subscriber count × contribution per subscription minus contact expenditure. The static example remains readable without JavaScript.
- The [public project directory](https://github.com/f-x-sys/Academic-Projects/tree/main/Machine-Learning-Bank%20Marketing), [project README](https://github.com/f-x-sys/Academic-Projects/blob/main/Machine-Learning-Bank%20Marketing/README.md), and [notebook](https://github.com/f-x-sys/Academic-Projects/blob/main/Machine-Learning-Bank%20Marketing/Machine-Learning-Bank%20Marketing.ipynb) were verified. The inspected standalone workflow and CSVs are in the local project copy. Historical evaluation does not measure the effect of a live campaign.

## Publish using Git

From an existing checkout of the [portfolio repository](https://github.com/f-x-sys/f-x-sys.github.io), replace the root `index.html` and `README.md`. Leave other repository files in place. If your publishing branch is `main`, run:

```sh
git add index.html README.md
git commit -m "Refresh analytics portfolio and bank marketing case study"
git push origin main
```

In the GitHub repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch** and select **main** and **/(root)** if this is a new configuration. For an existing setup, commit to the branch and folder shown there. Wait for the Pages deployment in **Actions**, then open **Visit site** from **Settings → Pages**.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
>>>>>>> da530c0 (portfolio updates)
