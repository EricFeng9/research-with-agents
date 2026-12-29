# Eric Feng's Research-with-Agents Framework

[简体中文](README.zh-CN.md) · [Agent guide](AGENTS.md) · [Experiment index](documents/experiments/index.md)

A GitHub template for deep learning projects where researchers and AI agents share the work, from a first hypothesis to a LaTeX paper. A new collaborator can find the current question, the code that ran, and the evidence behind each result without needing the previous chat.

## Start a project

1. Choose **Use this template → Create a new repository**. Choose private visibility for unpublished work.
2. Clone the new project and open it in your agent. Create `temp/` beside `src/` when needed. Git skips that directory, so a fresh clone will not contain it.
3. Give the agent a first task. Replace the example question with your own.

> Read AGENTS.md. I want to test whether a smaller image classifier can match a larger baseline. Check the experiment index, propose a controlled comparison and write the first version document. Leave training for a later request.

4. Review the [experiment index](documents/experiments/index.md). For remote runs, fill in the [server guide](documents/templates/server.md) in your project. Keep credentials outside Git. Use the [adaptation guide](documents/templates/adaptation.md) only if the hardware needs it.

## Find your way around

| Question | Start here |
| --- | --- |
| What did we learn and what comes next? | [Experiment index](documents/experiments/index.md) |
| Why did we design this version this way? | [Version document](documents/templates/version.md) |
| How do I reproduce a result? | [Experiment entry](documents/templates/experiment.md) and its run's `log/` |
| Which upstream code did we use? | [Baseline document](documents/templates/baseline.md) |
| Where does the paper go? | `documents/papers/<paper>/` with its LaTeX template, sources and figures |

## One example from start to finish

```text
src/MyModel/v1/configs/exp01_baseline.yaml
documents/experiments/MyModel/v1.md
outputs/MyModel/v1/260101_exp01_baseline_train/
├── log/    config.yaml, command.sh, console.log, metrics.csv
└── raw/    checkpoints/, visualizations/, predictions/
```

Develop code locally and push it to GitHub. The compute server pulls the code, runs the experiment and pushes only reviewed, lightweight logs. Pull those logs locally and update the version document. Copy large files over SSH only when requested. All paths are ordinary directories.

This template uses Markdown and Git. The examples describe a layout. Supply your own model code, compute environment and data.

## Before sharing

Inspect staged changes, including console logs and configuration files. Remove credentials, local paths, host identifiers, private data and unpublished results. Ignoring a file does not remove it from Git history. Keep third-party licenses with their code.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) · `LicenseRef-MITNC-1.0`

This custom license excludes Anthropic and related parties as defined in Section 2. Section 2(c) preserves independent users’ choice of tools for their own non-Anthropic purposes. Keep the required notices and exclusion when redistributing covered material.
