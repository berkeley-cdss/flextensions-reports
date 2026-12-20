# flextensions-reports

Screenshots and visual-diff reports for [flextensions](https://github.com/berkeley-cdss/flextensions), published by its **Visual Diffs** workflow. Nothing here is edited by hand.

| Path | Contents |
| --- | --- |
| [`main/`](main) | The latest screenshots of every page from `main`, with a `metadata.json` manifest. Replaced on every push to `main`. |
| `pr/<number>/` | The visual-diff report for an open pull request: `index.html` plus the before, after and difference images for pages that changed. Removed when the pull request closes. |

Everything is also served by GitHub Pages, so a report can be opened directly at `pr/<number>/` under this repository's Pages URL.

The screenshots show test data only (factory-generated users and courses).

See the "Visual Diffs" section of flextensions' `TESTING.md` for how they are produced.
