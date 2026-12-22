# CLAUDE.md

Guidance for working in this repository.

## What it is

COMPAct (ICRA 2026, arXiv 2510.07197): for a motor and a gear ratio, a brute-force search finds the
planetary gearbox (teeth, module, number of planets, face widths) that minimises
`K_Mass*mass + K_Eff*efficiency + K_Width*(planet face widths) + |ratio - requested|`, and writes the
variables of a parametric CAD model (SolidWorks or Onshape). Pure Python with NumPy; no GPU, no ROS.

## Run

```bash
pip install -r requirements.txt
python actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5     # one design
python -m pytest -q                                          # fast tests (needs pytest)
python tests/golden/golden.py check --workers 2              # golden outputs
```

Results go to `results/results_BruteForce_<motor>/`, CAD variables to `CADs/<TYPE>/` (or to
`$COMPACT_CAD_DIR`).

## Architecture

- `actOpt.py`: command line; `gearbox_runner.py`: table `GEARBOXES` (one entry per type), `build()`, `run()`.
- `ActuatorAndGearbox.py`: SSPG, CPG, WPG, DSPG: gearbox (constraints, efficiency, face width),
  actuator (mass model, CAD variables) and optimiser classes. `ActuatorAndGearbox_*.py` and
  `ActuatorandGearbox_*.py`: the types for frameless motors.
- `two_stage_search.py`: fast pair search for the double-stage types.
- `config_files/`: motors, materials, cost gains, limits and design parameters per type.
- `plots/simulation/`: data behind Figs. 5 and 6 of the paper; `plots/hardware_results/`: test-bench
  recordings behind Figs. 7-9 and their plotting scripts.
- `tools/actuator_map/`: later work (map over motors and ratios). `ISSUES.md`: known problems.

## Docker

- `Dockerfile`: Python 3.12, CPU only, user `demo`.
- `docker/fetch_paper_version.sh` + `docker/paper_version.sha256`: download the optimiser of commit
  1ef7605 (2025-09-17, the submission) and its stored results during the build.
- `docker/demo/paper_sweep.py`: runs one optimisation script of that version for chosen motors.
- `docker/demo/run_demo.py`: default command; repeats Table I and Fig. 6 and prints
  `[demo] RESULT: PASS|FAIL`.

The current version sizes gears with the measured peak torque of each motor and has other material
values and mass formulas than the submission, so its designs are not those of Table I.
