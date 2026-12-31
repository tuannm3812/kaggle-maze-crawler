# Coding Standards

This project follows the master standard in `~/Documents/GitHub/coding-standards/` (`coding_standards.md`, `notebook_standard.md` and `git_standard.md`). This file holds only what is specific to Maze Crawler. Applied on 31 December 2026, against the 27 December 2026 version of the standard.

## 1. Names

The project started before the current naming rules, so its files keep their names, as the master standard asks (§2):

- notebooks use one digit, such as `1_maze_crawler_starter.ipynb`;
- docs use two digits, `00` to `09`;
- `05_agent_version_log.md` holds both the experiments and the submissions;
- each runnable notebook has its own note in `docs/`.

## 2. Generated agent files

- Each notebook writes its own `main.py` and `submission.py`. Git ignores both.
- The `%%writefile main.py` cell must stand alone. It cannot use notebook variables or local modules.
- For that reason agent constants stay in the agent cells and in the `%%writefile` cell, not in the settings cell. This is a deliberate exception to the notebook standard (§3). The settings cell holds only what controls the notebook.
- A change to an agent goes in both copies.
- The verification cell compiles both files and checks that they match.

## 3. Running a notebook

- By default a notebook runs offline and only generates and checks the submission files.
- `RUN_SIMULATIONS = True` installs `kaggle-environments` and renders replays. It needs the internet.
- `RUN_BATCH_EVALUATION = True` also plays `EVAL_SEEDS` games per agent. It needs `RUN_SIMULATIONS`.
- `NOTEBOOK_VERSION` currently names the agent version in the version log. Set it to the new Kaggle version before a push.

## 4. Submission method

The competition scores a packaged agent (`main.py`), not a notebook run. This is the packaged-artifact exception in the master standard (§11). Before a submission, run the verification cell, play one smoke game and update the version log.

## 5. Replays and visuals

- Kaggle replays are the main evidence for agent behavior. Raw replay files stay out of git.
- Use the diagram images only when the figure dataset is attached.

## 6. Project setup

The master standard asks active projects for a `pyproject.toml` and a lock file. The competition is over, so this project has neither. Add them if work restarts. Until then, lint with the shared rules:

```bash
ruff check --isolated --select E4,E7,E9,F,I --per-file-ignores '*.ipynb:E402' .
```
