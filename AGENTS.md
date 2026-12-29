# Working with research agents

Use the researcher's preferred language. Start with the [experiment index](documents/experiments/index.md) for project context. Read only the relevant version, code and evidence. Follow the current task scope. A recorded plan alone does not authorize a run, upload or publication.

## Repository map

Example paths below are relative to the repository root. Create only what the task needs.

```text
.
├── AGENTS.md
├── README.md
├── README.zh-CN.md
├── .gitignore
├── src/
│   ├── BaselineA/                      upstream layout
│   └── MyModel/
│       ├── v1/
│       │   ├── models/  datasets/  losses/  utils/
│       │   ├── scripts/  tests/
│       │   ├── configs/
│       │   │   ├── exp01_baseline.yaml
│       │   │   └── exp02_ablation.yaml
│       │   ├── train.py
│       │   ├── test.py
│       │   └── requirements.txt
│       ├── v2/
│       └── v2.1/
├── temp/                               local scratch, ignored
├── documents/
│   ├── templates/                       reusable Markdown
│   ├── environments/                    server guides and optional adaptations
│   ├── experiments/
│   │   ├── index.md
│   │   ├── BaselineA.md
│   │   └── MyModel/
│   │       ├── v1.md
│   │       ├── v2.md
│   │       └── v2.1.md
│   └── papers/
│       └── MyPaper/
│           ├── main.tex  references.bib
│           └── sections/  figures/  tables/  supplementary/
├── outputs/
│   ├── BaselineA/260101_exp01_test/
│   │   ├── log/
│   │   └── raw/
│   └── MyModel/v1/260101_exp01_baseline_train/
│       ├── log/
│       └── raw/
│           ├── checkpoints/
│           ├── predictions/
│           └── visualizations/
├── datasets/                           shared inputs
├── checkpoints/                        shared pretrained weights
└── cache/                              reusable derived data
```

## Where to work

| Task | Read or update |
| --- | --- |
| Understand progress | [Index](documents/experiments/index.md) and the relevant version summary. Use the [index template](documents/templates/experiment-index.md) to restore its structure. |
| Explore an idea | Record the question, prior work and testable hypothesis in the relevant version document. Keep unassigned ideas in the index until they need a separate note. |
| Add a baseline | Keep upstream layout and license notices under `src/<model>/`. Use the [baseline template](documents/templates/baseline.md). |
| Design or change a model | Use the [version template](documents/templates/version.md) in `documents/experiments/<model>/<version>.md`. Keep design, implementation and experiment records together. |
| Run or assess an experiment | Append the [four-part entry](documents/templates/experiment.md) to that same document. Check actual code and logs. |
| Configure compute | Use [server](documents/templates/server.md) and optional [adaptation](documents/templates/adaptation.md) templates under `documents/environments/`. |
| Write a paper | Keep the venue's LaTeX template and manuscript together under `documents/papers/<paper>/`. Trace each reported number to a run or cited source. |

## Code and version boundaries

- Keep baseline and original code under `src/`. Match project names and versions across code, documents and outputs.
- A new core design gets a major version such as `v2`. A distinct design branch may use `v2.1`. Use experiment configs or switches for ablations, hyperparameters and training variations in the same design.
- Copy a parent version when needed and record its commit. Keep each version independently runnable. Do not import another version's code, use symlinks, alter search paths or dynamically load sibling implementations. Test in isolation without deleting other versions.
- Share third-party packages, datasets, compatible caches and pretrained weights. Record their identity. Distinguish weight initialization from exact training resumption.
- Put one-off scripts, downloads, scratch notes and intermediate files in `temp/`. Create it locally when needed. Promote reusable code into its owning version with tests. No reproducible command may depend on `temp/`.

## Experiment lifecycle

1. Identify the scientific question, comparison, data split, metrics and permitted resources. Check prior results before launching new jobs. Resolve routine details from the repository. Ask when a decision would change the research goal or require new authority.
2. Select a unique run directory. Use `outputs/<model>/<version>/YYMMDD_<experiment>_<train|test>/`. Omit the version level for unversioned baselines. Include seed or run number in the experiment name to distinguish repeats.
3. Record the background and effective configuration. Include the code commit and link the configuration snapshot. Preserve the original run identity on resume.
4. Check that the intended code and inputs load. Verify outputs, exit status and metric coverage. Put full logs under the run, then record results and conclusions in the same entry. Keep failures and explain missing data.
5. Refresh the version summary and index when findings or direction change. Make it clear what was proposed, run, measured or rejected. Never use test labels for tuning. Compare only compatible protocols.

## Local and remote workflow

- Develop code and maintain research documents locally. Review changes and push to the project's GitHub repository. On the compute server, pull cleanly and confirm the intended commit before running.
- Use ordinary directories. `log/` holds small, reviewed configuration snapshots, sanitized commands, console text, metrics and results. `raw/` holds large files, visualizations, predictions, per-run caches and training weights in `raw/checkpoints/`. Large console dumps belong in `raw/` with a small summary in `log/`.
- The server stages only the intended run's reviewed `log/` files and pushes them to GitHub. Pull locally before analysis. Preserve concurrent edits and avoid force pushes. Never commit credentials, private paths, sensitive data or unchecked logs.
- Keep big files on the machine that needs them. Transfer only requested files via SSH, SCP or rsync. Configure storage roots per host, without symlinks. Do not modify shared data or other users' jobs.
- On handoff, update the relevant entry and link the evidence. Separate pending work from completed results. Do not paste a transcript into the index.
