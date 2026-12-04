# IGD301 blog

- Keep course posts under content/posts/ as leaf bundles with an index.md and accompanying media.
- Keep PaperMod as a Git submodule at themes/PaperMod. Initialize it with `git submodule update --init --recursive` after cloning.
- Use Hugo Extended 0.169.0 for local and GitHub Pages builds. Run `hugo --gc --minify` from the project root and use `hugo server` to preview edits.
- Keep public/ and Hugo build artifacts ignored by Git. GitHub Pages deploys the artifact built from main.
- Match baseURL to the GitHub Pages repository URL, including its trailing slash. Check the home page, Posts, Tags, Search, and a published post after configuration changes.
