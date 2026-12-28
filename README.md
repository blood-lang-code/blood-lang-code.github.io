# Blood Lang Code

[Explore the experiments](https://blood-lang-code.github.io/)

A collection of applications built with [Blood](https://blood-lang.org/). Each project has a live demo, its own source repository and a versioned engineering notebook.

| Experiment | Status | Compiler | Demo | Source | Engineering notes |
| --- | --- | --- | --- | --- | --- |
| 001 · Tic Tac Toe | Live | Blood 0.0.25 | [Play](https://blood-lang-code.github.io/tic-tac-toe/) | [Repository](https://github.com/blood-lang-code/tic-tac-toe) | [INDICES.md](https://github.com/blood-lang-code/tic-tac-toe/blob/main/INDICES.md) |

## Build the index

Install [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25) and Clang 16 or newer. From this repository's root, run the following commands.

```sh
blood test
blood check
blood lint
blood run --release
```

[main.blood](main.blood) defines the catalog, layout and styles. [web.blood](web.blood) serializes the elements and escapes text and attributes. The output includes `public/index.html` and three redirects for the old game URLs. The demo links start at the domain root, so open them on the published site. [GitHub Actions](.github/workflows/pages.yml) builds and deploys `public/` on pushes to `main`.

## Add an experiment

1. Publish the application from its own repository under [blood-lang-code](https://github.com/blood-lang-code). Keep application code and tests there. Include a root `INDICES.md` with verified findings.
2. Check the project's live URL, source and engineering notes. Its repository name must match its Pages path.
3. Add an entry to `catalog()` with a unique three-digit number, repository slug, title, description, action, technical highlights, status, compiler version and artwork. Add a matching `Art` variant and drawing if needed.
4. Update the table above, run the checks, and verify the published links on desktop and mobile. Keep generated files out of source control.
