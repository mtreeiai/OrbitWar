# Orbit Wars - World Model Planning Agent

This repository contains the submitted Orbit Wars agent for the Reinforcement Learning course project.

## Structure

- `main.py`: Kaggle submission entry point.
- `orbit_lite/`: utility package for movement prediction, intercept aiming, garrison forecasting, candidate scoring, and greedy planning.
- `submission.tar.gz`: packaged Kaggle submission archive.

## Approach

The agent uses a world-model planning approach. It predicts future planet movement, estimates fleet reachability, computes intercept angles, evaluates capture feasibility, scores candidate launches, and selects actions using greedy planning.
