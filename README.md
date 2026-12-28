# Blood Lang Code

[Open the experiment index](https://blood-lang-code.github.io/)

Each experiment has its own repository under [blood-lang-code](https://github.com/blood-lang-code) and a matching GitHub Pages site. The index and every project's application code are written in [Blood](https://github.com/anomalyco/blood).

| Experiment | Try it | Code |
| --- | --- | --- |
| 01 · XOXOXO | [Play tic-tac-toe](https://blood-lang-code.github.io/xoxoxo/) | [xoxoxo](https://github.com/blood-lang-code/xoxoxo) |

## Build the index

Use Blood 0.0.25 and Clang 16 or newer. Run `blood test`, `blood check`, `blood lint` and `blood run --release`. The output is `public/index.html`. GitHub Actions publishes that directory to Pages after a successful build on `main`.

## Add an experiment

1. Use a new repository named for the project. Keep UI, logic, tests and any server code in Blood.
2. Publish the project at `https://blood-lang-code.github.io/<repo>/` and check its live URL.
3. Add a record to `catalog()` in [main.blood](main.blood) using the repository name as its slug. Include the title, description, action and artwork. The generator builds both links from that slug.
4. Update the table above and run the checks before publishing.
