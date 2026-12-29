# <Model> <version>

Create `documents/experiments/<model>/<version>.md`. Keep sections that explain the design and support reproduction. Remove example text as you fill the document.

## Overview

Give the goal, current stage, parent version and commit if applicable. Link the source and output directories.

Example — MyModel v1 tests whether a compact encoder preserves classification accuracy. Currently in design.

## Motivation

Describe the limitation, relevant publications and the hypothesis. Explain how a controlled experiment could disprove it.

## Method

Explain the architecture, module interfaces, objectives and inference path. Add equations, coordinate conventions and tensor shapes when relevant.

## Implementation

Link entry points, configurations, core modules and tests. Note deviations from the design and data or weight requirements.

## Experiments

Append one entry from `documents/templates/experiment.md` per experiment. Link separate training and evaluation runs when relevant. Keep their effective settings and results distinct.

## Version summary

- Supported findings and evidence
- Failed approaches and evidence
- Remaining uncertainties
- Suggested next step
