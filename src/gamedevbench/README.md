# GameDevBench → Harbor Adapter

## Overview

This adapter converts all **333 tasks** in Wayne Chi and colleagues’ GameDevBench into Harbor tasks. Each task pairs a starter Godot project from `tasks/` with a reference project from `tasks_gt/`. The Harbor oracle passed **333/333**. On a fixed 30-task sample, the upstream runner and Harbor both averaged **76.67% pass@1**. [Original repository](https://github.com/waynchi/gamedevbench) · [Adapted revision](https://github.com/waynchi/gamedevbench/tree/54589a477d6c1a15255707a861db6b01126797aa)

## What is GameDevBench?

An agent edits an existing Godot game to satisfy a natural-language request derived from a tutorial. Tasks cover 2D and 3D graphics, animation, user interfaces and gameplay logic. The submitted work can include scenes, GDScript, shaders and visual assets. An executable Godot test grades the resulting project. Each task earns 0 or 1, and the benchmark score is the fraction of tasks passed. [Project and leaderboard](https://waynechi.com/gamedevbench/) · [Paper](https://arxiv.org/abs/2602.11103)

## Adapter Features

| Harbor component | GameDevBench source and behavior |
| --- | --- |
| Agent workspace | The adapter generates the prompt with upstream `create_task_prompt` and applies the upstream file filter to the starter project. The agent edits the project in `/workspace`. |
| Verifier | Harbor transfers the finished workspace to a separate offline container. The verifier checks the formal test files against their upstream hashes, protects `/logs/verifier` and `/tests/payload` as `root` (`0700`), imports the project with Godot 4.4.1, and runs the upstream validator as unprivileged user `nobody` (UID 65534). |
| Oracle | Harbor installs the reference project from `tasks_gt/` into the workspace. It is graded with the same formal tests from `tasks/` used for agent submissions. Four reference projects have documented adjustments. |

## Generated Task Structure

```text
datasets/gamedevbench/
├── dataset.toml
├── generation_manifest.json
└── gamedevbench-task-0002/
    ├── task.toml
    ├── instruction.md
    ├── source_manifest.json
    ├── environment/project-task_0002/       # Agent’s starter project
    ├── environment/Dockerfile
    ├── solution/solve.sh
    ├── solution/project/                    # Oracle reference project
    ├── tests/test.sh
    ├── tests/Dockerfile
    └── tests/payload-task_0002/official/    # Upstream formal tests
```

The dataset manifest records the upstream revision and task list. Each task’s source manifest records the starter and reference archive hashes, formal test hashes and compatibility settings.

## Installation / Prerequisites

Task generation requires Python 3.11+, uv, Git LFS and the pinned upstream checkout with its task archives materialized. For evaluation, use standard Linux x86-64, Python 3.12+, and Docker with Compose v2 and Buildx under default security settings (no host `seccomp`, AppArmor, or `/proc` overrides required). The public Dockerfile installs Godot 4.4.1 and the upstream runtime dependencies. Current standard public-Dockerfile oracle and agent validations use Harbor 0.28.0; the earlier prebuilt-runtime parity runs used Harbor 0.23.0. [Harbor 0.23.0 revision](https://github.com/harbor-framework/harbor/tree/99218a4611e3bd76e49ce3b5f977e8c8134ad3ac)

## Usage: Create Task Directories

Run these commands from the **adapters repository root**. Replace `/path/to/gamedevbench` with the pinned upstream checkout. For all 333 tasks:

    uv run --frozen --project src/gamedevbench gamedevbench --source-dir /path/to/gamedevbench --output-dir datasets/gamedevbench

For the same 30 tasks used in the parity experiment:

    uv run --frozen --project src/gamedevbench gamedevbench --source-dir /path/to/gamedevbench --split parity --output-dir datasets/gamedevbench-parity

Use `--task-ids task_0002` for a single task, or `--limit N` for the first N tasks. The public Docker recipe is the default. Use `--runtime-image` to supply a prebuilt shared runtime. See `gamedevbench --help` for the full CLI.

## Run Evaluation / Harness

From the adapters repository root, run the oracle on the generated tasks:

    harbor run -p datasets/gamedevbench -a oracle -n 2 --max-retries 0

To run an installed agent from the public image, supply the model API host via `--allow-agent-host`:

    harbor run -p datasets/gamedevbench -a codex -m openai/gpt-6.1-sol --ak version=0.171.0 --allow-agent-host api.openai.com -n 1 --max-retries 0

Harbor allows network access during agent setup so it can install the selected agent. During execution, the agent can reach the model API host explicitly supplied with `--allow-agent-host`. The separate verifier stays offline. Harbor allows 600 seconds for the agent and 1,320 seconds for verification, which includes project import and testing. Each environment requests two CPUs and 4 GiB of memory. Use the local dataset path while registry publication is pending. [Example job configuration](run_gamedevbench.yaml) · [Dataset registration PR](https://github.com/harbor-framework/harbor-datasets/pull/319)

### Oracle validation

| Docker runtime | Tasks passed | Execution errors |
| --- | ---: | ---: |
| Prebuilt shared runtime, full dataset | 333/333 | 0 |
| Public Dockerfile, single-task build and oracle check | 1/1 | 0 |
| Public Dockerfiles, full dataset with Harbor 0.28.0 (prior host `/proc` setting) | 333/333 | 0 |
| Public Dockerfiles, standard default Docker with Harbor 0.28.0 | 333/333 | 0 |

All full runs gave every task reward 1 with the original formal test hashes. The latest standard-Docker full run (`gdb-harbor-standard-20261216`) ran all 333 unmodified public tasks on Harbor `0.28.0` under default Docker security (`Seccomp=2`, zero host overrides), passing 333/333 with 0 execution errors and 333/333 formal test hash matches. Aligned controls on the same zero-privilege template verified: headless (`task_0006`) and display (`task_0030` via `xvfb-run`) oracle `1.0`, unmodified starter `0.0`, unreadable official `test.gd` raising `PermissionError` / `RewardFileNotFoundError` with no reward, an injected autoload attempting to write `/logs/verifier/reward.txt` and print a spoofed `VALIDATION_PASSED` rejected (`0.0`), Codex and Claude Code dummy-key setup reaching HTTP 401, and a live-key `codex@0.171.0` (`gpt-6.1-sol`, xhigh) end-to-end run on `task_0006` via `--allow-agent-host` scoring `1.0`. [Run summary](docs/oracle-summary.json) · [Standard-Docker 333/333 & control evidence](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/tree/0f6f2bcf99d8c0054be0272a600fea2b576e2061/adapters/gamedevbench/oracle/public-docker-standard-2026-12-16) · [Prior public-build archive](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/tree/367c187eef71d6cb8aa8a169a10e99255945340f/adapters/gamedevbench/oracle/public-docker-2026-12-16) · [Original run screenshot](docs/oracle-terminal-screenshot.png) · [Original captured output](docs/oracle-terminal.txt)

## Comparison with Original Benchmark (Parity)

Both runners used Codex 0.171.0, model ID `gpt-6.1-sol`, xhigh reasoning effort and a 600-second agent timeout. The experiment ran on Docker with ModelRouter. Harbor used its built-in Codex agent and the original benchmark used its upstream Codex runner.

| Agent | Model | Metric | Number of Runs | Dataset Size | Original Performance | Harbor Performance |
| --- | --- | --- | --- | --- | --- | --- |
| Codex 0.171.0 | GPT-6.1 Sol (xhigh) | pass@1, mean ± sample SEM | 3 per runner | 30/333 (9.01%) | 76.67% ± 5.09 pp | 76.67% ± 0.00 pp |

The original runner passed **25, 24 and 20** tasks in successive runs. Harbor passed **23, 23 and 23**. Both runners passed 69 of 90 scored trials. SEM is calculated across the three run percentages and reported in percentage points. [Experiment metadata](parity_experiment.json) · [Per-task results](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/blob/d1e2329f2b0464cd61891b05706465c53f35dd12/adapters/gamedevbench/paired_tasks.csv)

The original runner's first-attempt counts were **24, 23 and 18**. The reported counts include the offline regrade of the three saved outputs for task 0052 after applying the same Linux scene-name alias as Harbor, plus the successful retry for task 0193 after a provider stream disconnect in round 3. [Score provenance](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/blob/d1e2329f2b0464cd61891b05706465c53f35dd12/adapters/gamedevbench/score_provenance.md)

**Sample selection.** The sample was fixed before inference. It includes both tasks that needed display settings on Linux, one task that already required a display upstream, 12 headless variants and 15 other headless tasks. Within each group, selection used a hash of the pinned revision and task ID, taking at most one task per variant lineage and three per known source repository. The packaged manifest lists all 30 IDs and the selection rules. [Parity manifest](src/gamedevbench/tasks.parity30.yaml)

**Reproduction.** Follow the linked instructions to prepare the 30 projects and start the provider gateway. From the evidence directory, start one command per runner in separate terminals. After both finish, repeat for rounds 2 and 3 with the matching round number and job name. [Setup, configuration and trajectories](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/blob/d1e2329f2b0464cd61891b05706465c53f35dd12/adapters/gamedevbench/README.md)

```bash
bash reproduce/run-original.sh 1
harbor run -c config.yaml --job-name parity-run1 --max-retries 0
```

## Notes & Caveats

| Affected tasks | Compatibility change |
| --- | --- |
| 0030, 0059 | Enable a display during validation. |
| 0051, 0052 | On case-sensitive Linux filesystems, supply a missing scene-name alias: `Main.tscn` resolves to `main.tscn` in 0051, and `player.tscn` resolves to `Player.tscn` in 0052 (the `0052` alias was also applied offline when regrading the three saved original-runner outputs in parity). |
| 0082 | The oracle retains the 15 walk atlas regions and repeats two existing frames on each cyclic run timeline to meet the formal 17-frame check. |
| 0089 | The oracle retains the combined statistics label and adds the individual labels checked by the formal test. |
| 0107 | The oracle defers the shader swap until the tested method is called with the original base materials. |
| 0112 | The oracle places the wall frame on the border of the Background rectangle. |

The last four changes apply only to the reference projects. Select `--oracle-profile original` to generate the filtered references without those changes. All profiles use the upstream formal tests. [Upstream reference PR](https://github.com/waynchi/gamedevbench/pull/16)

The offline verifier uses Harbor's separate `no-network` container under Docker's default capabilities, seccomp, and AppArmor settings (no nested Bubblewrap or host security overrides). During validation, `/logs/verifier`, `/tests`, and `/tests/payload` are restricted to `root` (`0700`), official test files are `0444`, and Godot runs as unprivileged user `nobody` (UID 65534) with an isolated environment and `xvfb-run` when `requires_display` is set. Formal test hashes are checked before and after execution. [Harbor verifier](https://github.com/harbor-framework/harbor/blob/99218a4611e3bd76e49ce3b5f977e8c8134ad3ac/src/harbor/verifier/verifier.py#L257-L266)

An infrastructure failure leaves the verifier report and logs without a reward. Harbor treats the missing reward as a verifier error. A completed validation earns a pass only with a single success marker and no failure marker. The submitted project and the official test still share the Godot process, so the check rejects ambiguous output while the upstream in-process grading limitation remains. [Harbor verifier](https://github.com/harbor-framework/harbor/blob/99218a4611e3bd76e49ce3b5f977e8c8134ad3ac/src/harbor/verifier/verifier.py#L257-L266)

A six-task public build previously timed out before grading with a 1,200-second setup budget. The public build allowance is now 3,600 seconds. Daytona support and campaign acceptance of the Docker/ModelRouter runs are pending. [Parity evidence PR](https://huggingface.co/datasets/harborframework/parity-experiments/discussions/323)

## Troubleshooting

- **Task archive checksum mismatch.** Check the upstream revision and run `git lfs pull` in that checkout. A Git LFS pointer in place of the ZIP will fail the manifest check.
- **Verifier fails during validation or display setup.** Inspect `/logs/verifier/official_result.json` and `/logs/verifier/official_validation.log` for the exception details, `outer_security`, and Godot/Xvfb output.
- **Responses gateway without WebSocket support.** If you run Codex against a custom OpenAI Responses-compatible gateway that does not support WebSockets, set `supports_websockets = false` in your Codex provider configuration so Codex uses HTTPS directly instead of retrying WebSocket connections.

## Citation

```bibtex
@misc{chi2026gamedevbenchevaluatingagenticcapabilities,
  title={GameDevBench: Evaluating Agentic Capabilities Through Game Development},
  author={Wayne Chi and Yixiong Fang and Arnav Yayavaram and Siddharth Yayavaram and Seth Karten and Qiuhong Anna Wei and Runkun Chen and Alexander Wang and Valerie Chen and Ameet Talwalkar and Chris Donahue},
  year={2026},
  eprint={2602.11103},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  url={https://arxiv.org/abs/2602.11103}
}
```

## Authors & Contributions

Wayne Chi and colleagues created GameDevBench and released the benchmark under Apache-2.0. Individual task assets retain their upstream attribution. Tianshi Xu (`tianshixu@stu.pku.edu.cn`) contributed the Harbor adapter. [Original benchmark](https://github.com/waynchi/gamedevbench) · [Adapter metadata](adapter_metadata.json)
