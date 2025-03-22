[README](https://github.com/djmaxus/matlab-repo-init/blob/main/README.md)

## Specify supported MATLAB versions

You can specify a set of MATLAB releases in [`matlab.yml`](https://github.com/djmaxus/matlab-repo-init/blob/main/.github/workflows/matlab.yml) workflow. 
I suggest specifying only minimum and maximum versions to reduce computations.

If a workflow run fails, read the logs to identify errors.

**Note** that `matlab.buildtool.tasks.CodeIssuesTask` was introduced in **2023b**, 
and [buildtool](https://mathworks.com/help/matlab/matlab_prog/overview-of-matlab-build-tool.html) itself in **2022b**

```yml
on:
  workflow_call:
  workflow_dispatch:

jobs:
  buildtool:
    strategy:
      matrix:
        release: [R2023b, R2024b] # List MATLAB releases here
    name: MATLAB checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: matlab-actions/setup-matlab@v2
        with:
          release: ${{ matrix.release }}
          cache: true
      - uses: matlab-actions/run-build@v2
```

## Adjust Code Checks

This template works in a **strict mode by default**: all warnings are treated as errors by the `buildtool`
and thus the [`matlab.yml`](https://github.com/djmaxus/matlab-repo-init/blob/main/.github/workflows/matlab.yml) workflow

```matlab
% In buildfile.m
plan(task) = CodeIssuesTask(WarningThreshold=0);
```

I recommend keeping it this way and configuring Code Analyzer instead.

### Configure Code Analyzer

#### Suppress individual warnings

A warning can be suppressed individually if it is considered false-positive or non-critical.

#### Advanced configuration

https://uk.mathworks.com/help/matlab/matlab_env/configure-code-analyzer.html