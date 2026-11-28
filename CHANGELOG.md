# Changelog

All notable changes to this project are documented in this file. One version covers both
the GitHub Action and the GitLab CI/CD component.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0] - 2026-11-28

### Added
- **The GitLab CI/CD component runs jPipe Runner**, as the action does on GitHub. It was
  a scaffold that ran nothing. Its job installs the runner, runs the justification
  against its step libraries, keeps the reports, the log and the diagram as the job's
  artifacts, and fails with the runner's exit code. Its inputs are the action's, with the
  same names and defaults, but for the GitHub-only ones; `stage`, `job-name` and `image`
  are GitLab's own, and `incremental` needs `baseline` there. The image, by default
  `python:3.11-slim`, needs bash and Python, with the packages the step libraries import
  (#17, #18, [ADR-0004](docs/adr/0004-the-gitlab-component-carries-scripts-inline.md)).
- **A JUnit XML report of the run**, `junit.xml`, beside the JSON report: one test case
  per element, failed or skipped with its reason and its diagnostics, and one for
  validation, which errors when nothing ran. A run that fails the job with no element
  failed, or wrote no report this action reads, gets one more test case that errors with
  the exit code. On GitLab, the merge request's test summary shows it; on GitHub, it is
  in the artifact, and the `junit` output gives its path for a test report action (#19).
- **The GitLab component posts the run on the merge request**, as the action comments on
  a pull request, and edits that note on later runs of the job. It needs `gitlab-token`,
  a new GitLab-only input that names the masked CI/CD variable holding a project access
  token with the `api` scope, such as `$JPIPE_GITLAB_TOKEN`: `CI_JOB_TOKEN` cannot post
  notes. `comment` works as on GitHub, and `comment: "false"` posts none (#31).

### Changed
- **⚠️ Breaking: the action installs jPipe Runner 4.6.0 by default**, where it installed
  4.5.0, and reads its JSON report, schema 3.0, as well as those of 1.x and 2.x. The
  action's 2.x could not read it: with `runner-version: 4.6.0`, it gave no verdict, and
  its comment only the text report. `runner-version: 4.5.0` keeps the old runner. The runner's
  changes in 4.6.0 reach workflows that leave `runner-version` unset (README, *Upgrading
  from 2.x*):
  - every diagnostic code is renumbered, from `JPnnn` to `PnnS`, a phase, a number and a
    severity: `JP019` is now `R01E`, `JP016` `V05E`, and `JP027` `V16W`. A script or a
    test that matches a `JPnnn` in the log or the reports must be updated (jPipe Runner's
    [`rules.md`](https://github.com/jpipe-mcscert/jpipe-runner/blob/main/docs/rules.md#codes-before-460)
    maps each one);
  - the JSON report, the `report` output, is schema 3.0: a program that checks its major
    version must accept 3;
  - a step whose ids designate no element of the model is left out of the run, no longer
    refused (`JP015`), so that a step library shared between models no longer fails the
    models that use part of it;
  - a declaration the runner refuses, such as a parameter neither consumed nor observed,
    is `I03E`, no longer the `JP020` of a library that crashed;
  - step libraries with the same file name run together, no longer refused (`JP021`),
    and are named after their directory as well, such as `tested_steps`; one that imports
    another by the file name they share, `import steps`, now fails to import (`I02E`).

  With `incremental: true`, the cache now keeps a baseline per jPipe Runner version, as
  installed: a pull request whose runner differs from the base branch's last push runs
  every element, where it would have restored a report its runner may refuse, as 4.5.0
  refuses 4.6.0's. So a pull request runs in full after the upgrade, until a push to the
  base branch saves a baseline of 4.6.0 (#34).

### Fixed
- **Installing Graphviz no longer fails the action where it cannot run `sudo apt-get`.**
  It ran `sudo` even as root, and failed in a container without it; without `apt-get`,
  or without a `sudo` that asks no password, it failed when `dot` was missing. It now
  installs as root without `sudo`, and elsewhere warns that the diagram may not be drawn.
- **A relative `python-executable` with a `working-directory`** ran jPipe Runner with
  another Python than the one it was installed into, found from `working-directory`
  rather than the workspace. Both now use the workspace's.
- **A git ref as `runner-version` installs where there is no git**, from GitHub's
  archive of it.

## [2.0.0] - 2026-11-24

### Added
- **`incremental` runs a pull request again only where it changed** (jPipe Runner's
  `--incremental`, 4.5.0 or later). A push runs in full, and saves its report in the
  GitHub Actions cache; a pull request starts from its base branch's last report (or the
  default branch's, until the base branch has one), runs again what changed since, and
  reuses the rest, with the whole argument's verdict. The comment says what ran again,
  and why. `baseline` names a report to start from instead, on any event. With an older
  runner, an incremental run (a pull request's, or any run with `baseline`) stops with a
  usage error, exit code 2. An incremental run is only as sound as the step libraries'
  declarations (#16).
- **`jobs` runs independent steps together**: up to that many at a time, or one per CPU
  with `auto`, when the argument does not order them (jPipe Runner's `--jobs`, 4.4.0 or
  later). Empty by default: one step at a time. The step libraries must be written for it
  (#13).
- **`verbosity` sets what jPipe Runner logs**: `quiet`, `normal` (the default, when
  empty), `verbose` or `debug`. The log, in the comment and the artifact, then says which
  Python ran the steps, the libraries a glob matched and `sys.path`, which a library that
  cannot be imported (`JP020`) needs. A re-run with debug logging turned on uses `debug`,
  unless the workflow set a verbosity. Another value is a usage error, exit code 2 (#9).

### Changed
- **⚠️ Breaking: the action installs jPipe Runner 4.5.0 by default**, where it installed
  4.0.0. `runner-version: 4.0.0` keeps the old one. The runner's breaking changes since
  4.0.0 reach workflows that leave `runner-version` unset (README, *Upgrading from 1.x*):
  - the paths an evidence observes are relative to the step library's file, no longer to
    `working-directory`: a library outside it fails with `JP019` until its paths are
    rewritten (4.1.0);
  - a composed model compiled by jPipe older than 4.0.0 stops with `JP016`, and must be
    compiled again (4.3.0);
  - `JP027` is a new warning, which `strict: true` counts as an error (4.3.0).

  From now on the default follows the runner's semantic version: a minor or patch release
  of the runner moves it in a minor or patch release of the action, and a major one in a
  major release ([ADR-0003](docs/adr/0003-the-default-runner-follows-semver.md), #11).
- **The pull request keeps one comment per workflow and artifact name.** Each run added
  a new comment, and a pull request pushed ten times collected ten reports. A run now
  edits the comment the action wrote before, found by a hidden marker on its first line,
  and `comment-id` is that comment's id; GitHub keeps the earlier reports in the
  comment's edit history. The comment, and the job summary, end with the commit and the
  run they report, and a run whose commit is no longer the pull request's head leaves
  the comment alone. Comments written by earlier releases have no marker: the first run
  after upgrading adds one more comment, which later runs edit (#10).

### Fixed
- **A PNG, PDF, JPEG or GIF diagram shows its status symbols** (✔ ✘ ◌ ⚠), which jPipe
  Runner draws since 4.1.0. Graphviz draws them with a font installed on the machine, and
  without one that has them they came out as empty boxes: for a format other than `svg`,
  the action now installs DejaVu Sans when it is missing, where `apt-get` can, and warns
  elsewhere (#14).
- **A report the action cannot read no longer costs the comment.** The action reads the
  JSON report of schema versions 1.x and 2.x, those of jPipe Runner 4.0 to 4.5. A report
  of another version, from a future runner, or one that is not JSON, crashed the comment
  step: the pull request got no comment, and the job no summary. The comment now gives
  the exit code, says that the action cannot read the report, and shows the text report
  and the log; the job gets a warning, and `verdict` is empty (#8).
- **The action runs in a matrix without `artifact-name`.** Every job of a matrix took
  the default artifact name, `jpipe-runner-<job>`, and an artifact name must be unique
  in a run, so every job after the first failed to upload its reports. In a matrix, the
  default name now ends with the job's index in it: `jpipe-runner-<job>-<index>`. A job
  outside a matrix keeps its name. **A matrix job that uploaded alone**, its action step
  skipped in the other jobs, **is renamed** too: a later job that downloads
  `jpipe-runner-<job>` must set `artifact-name`. So must a reusable workflow called from
  a matrix, which sees only its own job (#22).
- **`runner-version` installs post and dev releases from PyPI**, such as `4.4.0.post1`
  or `4.5.0.dev1`. It took them for git refs of jpipe-runner's repository, which do not
  exist, and the installation failed.

### Removed
- **⚠️ Breaking: the `dataflow` input and output.** jPipe Runner 4.1.0 removed
  `--dataflow`: it draws one diagram, the dataflow, and `--diagram` draws it. With
  `runner-version` set to 4.1.0 or later, `dataflow: true` made the runner refuse its
  command line (exit code 2), and the job failed without a report. With runner 4.1.0 or
  later, the `diagram` output is the dataflow; with 4.0.0, it is the argument alone, and
  the dataflow is no longer drawn. A workflow that still sets `dataflow` gets GitHub's
  "unexpected input" warning, and one that reads `outputs.dataflow` gets nothing (#6,
  #12).

### Not yet
- The GitLab CI/CD component is still a scaffold: none of the above reaches it yet.

## [1.0.0] - 2026-11-11

### Added
- **The GitHub Action runs jPipe Runner 4**
  ([ADR-0002](docs/adr/0002-runner-4-github-first.md)). It is named *jPipe CI*; *jPipe
  Runner* stays the name of the v3 action, in jpipe-runner's repository (up to v3.6.0).
  It moves here from jpipe-runner's root, where it ran jPipe Runner 3
  (jpipe-mcscert/jpipe-runner#130), and is rebuilt on the runner's JSON report
  (jpipe-mcscert/jpipe-runner#132). It installs the runner (`runner-version`: a PyPI
  release, `4.0.0` by default, or a git ref of its repository), runs a justification
  against its step libraries, fails the job with the runner's exit code, and reports: a
  pull request comment with the verdict, the elements that did not pass and why, every
  diagnostic with its fix, and the text report; the same as the job's summary; and the
  reports and diagrams as an artifact. `embed-image` commits the diagram to a branch and
  shows it in the comment, from a private repository too.
- Inputs: `justification`, `library`, `python-path`, `working-directory`, `strict`,
  `dry-run`, `diagram-format`, `dataflow`, `python-executable`, `runner-version`,
  `artifact-name`, `comment`, `embed-image`, `image-repo`, `image-branch`, `image-path`,
  `image-commit-message`, `github-token`, `github-readonly-token`. Outputs: `result`,
  `verdict`, `report`, `diagram`, `dataflow`, `comment-id`. The README maps the inputs of
  jpipe-runner's v3 action to these.

### Not yet
- The GitLab CI/CD component is still a scaffold, and does not mirror the action's inputs.
