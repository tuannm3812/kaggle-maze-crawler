# kaggle-maze-crawler

Mike's rule-based agents for the Kaggle competition Maze Crawler, a two-player strategy game that ended in June 2026. The notebooks generate the submitted `main.py`. There is no trained model here.

## Standards

Follow the master standard at `~/Documents/GitHub/coding-standards/`.
Project-specific rules and deliberate overrides: @docs/00_coding_standards.md

## Evidence locations

- `docs/02_eda_insights.md`: game and replay observations
- `docs/05_agent_version_log.md`: every agent version, its settings and public score
- `docs/08_replay_strategy.md`: replay comparison behind the miner agents

## Current state

The competition is over and the agents are frozen. Highest public score: Worker V2, around `1289.6` with a peak around `1348` (`docs/07_next_steps.md`).

## Open risks

- The agent code appears twice in each notebook: in the numbered agent cells and again in the `%%writefile main.py` cell. Only the second copy is submitted. Change both or they drift apart.
- Worker V12 restores the early V2-style code but was never compared with the exact Kaggle V2 output.
- Several versions are still marked `pending` in the version log. Do not fill in a score without a source.
