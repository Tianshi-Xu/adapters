# GameDevBench → Harbor Adapter

## Overview

This adapter converts all **333 tasks** in Wayne Chi and colleagues’ GameDevBench into Harbor tasks. Each task pairs a starter Godot project from `tasks/` with a reference project from `tasks_gt/`. Using Harbor `0.28.0` and the unmodified public task Dockerfiles under default Docker security (`Seccomp=2`), the Harbor oracle passed **333/333**, and paired 30-task evaluation averaged **80.00% ± 1.92 pp** (Original) and **76.67% ± 0.00 pp** (Harbor). [Original repository](https://github.com/waynchi/gamedevbench) · [Adapted revision](https://github.com/waynchi/gamedevbench/tree/54589a477d6c1a15255707a861db6b01126797aa)

## What is GameDevBench?

An agent edits an existing Godot game to satisfy a natural-language request derived from a tutorial. Tasks cover 2D and 3D graphics, animation, user interfaces and gameplay logic. The submitted work can include scenes, GDScript, shaders and visual assets. An executable Godot test grades the resulting project. Each task earns 0 or 1, and the benchmark score is the fraction of tasks passed. [Project and leaderboard](https://waynechi.com/gamedevbench/) · [Paper](https://arxiv.org/abs/2602.11103)

## Adapter Features

| Harbor component | GameDevBench source and behavior |
| --- | --- |
| Agent workspace | The adapter generates the prompt with upstream `create_task_prompt` and applies the upstream file filter to the starter project. The agent edits the project in `/workspace`. |
| Verifier | Harbor transfers the finished workspace to a separate offline container (`Seccomp=2`, zero host security overrides). The verifier checks formal test files against their upstream SHA-256 hashes, protects `/logs/verifier` and `/tests/payload` as `root` (`0700`), protects formal parent directories with `root:nogroup` (`01775` sticky bit) and formal files as `root:root` (`0444`), imports the project with Godot 4.4.1, and runs the upstream validator as unprivileged user `nobody` (UID 65534). |
| Oracle | Harbor installs the reference project from `tasks_gt/` into the workspace and grades it with the same formal tests from `tasks/`. Four reference projects include documented compatibility adjustments. |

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

Task generation requires Python 3.11+, `uv`, Git LFS and the pinned upstream checkout with its task archives materialized. Evaluation requires standard Linux x86-64, Python 3.12+, Harbor `0.28.0`, and Docker with Compose v2 and Buildx under default security settings (no host `seccomp`, AppArmor, or `/proc` overrides). The public Dockerfile installs Godot 4.4.1 and the upstream runtime dependencies.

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

Harbor allows network access during agent setup so it can install the selected agent. During execution, `[agent]` uses `network_mode = "allowlist"` (`allowed_hosts = []`), restricting network access to hosts passed via `--allow-agent-host`, while the separate verifier stays offline. Harbor allows 600 seconds for agent execution, 1,320 seconds for verification (including project import and testing), and 3,600 seconds for public Docker environment builds. Each environment requests two CPUs and 4 GiB of memory. [Example job configuration](run_gamedevbench.yaml) · [Dataset registration PR](https://github.com/harbor-framework/harbor-datasets/pull/319)

### Oracle validation

| Docker runtime | Tasks passed | Execution errors |
| --- | ---: | ---: |
| Public Dockerfiles, standard default Docker (Harbor 0.28.0) | 333/333 | 0 |

All 333 unmodified public tasks ran on Harbor `0.28.0` under default Docker security (`Seccomp=2`, zero host overrides), scoring reward **1.0** on every task with 0 execution errors and 333/333 matching formal test hashes and `01775`/`0444` `lstat` invariants before and after validation. Aligned controls on the same zero-privilege template verified headless (`task_0006`) and display (`task_0030` via `xvfb-run`) oracle `1.0`, unmodified starter `0.0`, unreadable official `test.gd` raising `PermissionError` / `RewardFileNotFoundError` without writing a reward file, an injected autoload attempting reward writes, `/tests/verify.py` reads, test deletion/directory rename, and spoofed `VALIDATION_PASSED` output blocked (`0.0`), Codex and Claude Code dummy-key setup reaching HTTP 401, and a live `codex@0.171.0` (`gpt-6.1-sol`, xhigh) end-to-end run on `task_0006` scoring `1.0`. [Run summary](docs/oracle-summary.json) · [Oracle & control evidence](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/tree/0c6e9a4f43a0cbc830f6bcf7c65f27371accc2ab/adapters/gamedevbench/oracle/public-docker-standard-2026-12-16)

## Comparison with Original Benchmark (Parity)

Both runners used Codex `0.171.0`, model ID `gpt-6.1-sol`, `xhigh` reasoning effort, disabled web search, disabled multi-agent features, and a 600-second agent timeout on Docker with ModelRouter (`supports_websockets = false`). Harbor used its built-in Codex agent (`Harbor 0.28.0`, unmodified public Dockerfiles, `max_retries = 0`) and the original benchmark used its upstream Codex runner with live `original_case_alias.py`.

| Agent | Model | Metric | Number of Runs | Dataset Size | Original Performance | Harbor Performance |
| --- | --- | --- | --- | --- | --- | --- |
| Codex 0.171.0 | GPT-6.1 Sol (xhigh) | pass@1, mean ± sample SEM | 3 per runner | 30/333 (9.01%) | 80.00% ± 1.92 pp | 76.67% ± 0.00 pp |

The original runner passed **24, 25 and 23** tasks across three independent runs (`72/90` trials). Harbor passed **23, 23 and 23** (`69/90` trials). Both runners’ run-score ranges overlap (`[76.67%, 83.33%]` vs `[76.67%, 76.67%]`), and all 90 Harbor trials passed formal test hash and `harbor-separate-container` isolation checks. [Experiment metadata](parity_experiment.json) · [Per-task results](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/blob/0c6e9a4f43a0cbc830f6bcf7c65f27371accc2ab/adapters/gamedevbench/parity/public-docker-standard-2026-12-16/paired_tasks.csv) · [Parity evidence & reproduction](https://huggingface.co/datasets/TianshiXu/gamedevbench-parity-experiments/tree/0c6e9a4f43a0cbc830f6bcf7c65f27371accc2ab/adapters/gamedevbench/parity/public-docker-standard-2026-12-16)

**Sample selection.** The 30-task sample was fixed before inference. It includes both tasks requiring display configuration on Linux (`0030`, `0059`), one task requiring a display upstream (`0072`), 12 headless variants and 15 other headless tasks, ranked by a hash of the pinned revision and task ID with at most one task per variant lineage and three per source repository. [Parity manifest](src/gamedevbench/tasks.parity30.yaml)

**Reproduction.** Generate the 30-task parity split with `--split parity` and run the paired runners across three rounds:

```bash
uv run --frozen --project src/gamedevbench gamedevbench --source-dir /path/to/gamedevbench --split parity --output-dir datasets/gamedevbench-parity
harbor run -p datasets/gamedevbench-parity -a codex -m openai/gpt-6.1-sol --ak version=0.171.0 --allow-agent-host <model-host> -n 6 --max-retries 0
```

## Notes & Caveats

| Affected tasks | Compatibility change |
| --- | --- |
| 0030, 0059 | Enable a display during validation. |
| 0051, 0052 | On case-sensitive Linux filesystems, supply a missing scene-name alias during validation: `Main.tscn` resolves to `main.tscn` in 0051, and `player.tscn` resolves to `Player.tscn` in 0052. |
| 0082 | The oracle retains the 15 walk atlas regions and repeats two existing frames on each cyclic run timeline to meet the formal 17-frame check. |
| 0089 | The oracle retains the combined statistics label and adds the individual labels checked by the formal test. |
| 0107 | The oracle defers the shader swap until the tested method is called with the original base materials. |
| 0112 | The oracle places the wall frame on the border of the Background rectangle. |

The last four changes apply only to reference projects. Select `--oracle-profile original` to generate unfiltered references; all profiles use the unmodified upstream formal tests. [Upstream reference PR](https://github.com/waynchi/gamedevbench/pull/16)

- **Verifier isolation & invariants:** Grading runs inside Harbor’s separate `no-network` container under Docker default `Seccomp=2` and AppArmor settings (no nested Bubblewrap or host security overrides). During validation, `/logs/verifier`, `/tests`, and `/tests/payload` are restricted to `root` (`0700`), formal test parent directories are owned by `root:nogroup` with sticky mode `01775` and formal files are `root:root` (`0444`), and Godot runs as unprivileged user `nobody` (UID 65534) with an isolated environment and `xvfb-run` when `requires_display` is set. Formal test SHA-256 digests and `os.lstat` path invariants are verified before and after execution. [Harbor verifier](https://github.com/harbor-framework/harbor/blob/99218a4611e3bd76e49ce3b5f977e8c8134ad3ac/src/harbor/verifier/verifier.py#L257-L266)
- **Failure & marker handling:** Infrastructure errors leave no `reward.txt` so Harbor raises `RewardFileNotFoundError` rather than scoring 0. Following upstream GameDevBench, formal test scenes run inside the submitted project’s Godot process; `verify.py` requires exactly one `VALIDATION_PASSED` marker and zero `VALIDATION_FAILED` markers to score 1.
- **Maintainer platform acceptance:** Campaign acceptance of the Docker + ModelRouter parity runs and Daytona access remain subject to maintainer confirmation. [Parity discussion](https://huggingface.co/datasets/harborframework/parity-experiments/discussions/323)

## Troubleshooting

- **Task archive checksum mismatch.** Check the upstream revision and run `git lfs pull` in that checkout. A Git LFS pointer in place of the ZIP fails the manifest check.
- **Verifier fails during validation or display setup.** Inspect `/logs/verifier/official_result.json` and `/logs/verifier/official_validation.log` for exception details, `outer_security`, and Godot/Xvfb output.
- **Responses gateway without WebSocket support.** When running Codex against a custom OpenAI Responses-compatible gateway that does not support WebSockets, set `supports_websockets = false` in your Codex provider configuration so Codex uses HTTPS directly instead of retrying WebSocket connections.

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
