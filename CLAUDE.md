# CLAUDE.md

NumPy/SciPy library (optional PyTorch backend) that computes the collision probability of two convex polygons with
Gaussian pose and velocity errors. Code of "Precise and Efficient Collision Prediction under Uncertainty in
Autonomous Driving" (ICRA 2026, arXiv 2510.05729).

## Build and run
- `uv sync --extra use_torch`, then `uv run state_coll_prob --use_torch` and `uv run traj_coll_prob --use_torch`.
- With pip use `pip install -e .`: the wheel does not contain `src/script_*.py`, so the console scripts fail after `pip install .`.

## Architecture (`src/`)
- `script_collision_state.py`, `script_collision_trajectory.py`: benchmark scripts. The second holds the two scenarios of Table I.
- `collision_probability_estimation/params.py`: seed, number of quadrature nodes (21), heading range (4 sigma).
- `np_impl/coll_state_overlap.py`: single state (Monte Carlo, inclusion-exclusion, analytic overlap, Mahalanobis).
- `np_impl/coll_trajectories.py`: the same along trajectories, plus `boundary_crossing` and Monte Carlo of trajectories.
- `np_impl/utils.py`: Minkowski sum (`collision_polygon`), constant velocity EKF (`simple_prediction`), convolution of Gaussians.
- `torch_impl/`: the same functions in PyTorch.
- `boundary_crossing` returns the probability and the crossing *rate* per step, not the cumulative probability.
- Several trajectory functions overwrite the heading variance of the covariances passed in when `with_orientation=False`: pass copies.

## Docker (replication)
- `Dockerfile`: CPU image with the versions of `uv.lock`. `docker/run_demo.sh [paper|timing|torch|random]` runs the
  authors' scripts and then `docker/evaluate.py`, which compares with the paper and with an independent Monte Carlo reference.
- `QUAD_NODES=51` selects the quadrature of the paper; `OUT_JSON=<file>` saves the numbers.
- `docker/suggested_fixes.patch` and `docker/check_fixes.py`: corrections of the heading part (numpy and torch), not applied; test with `run_demo.sh fixes`.
