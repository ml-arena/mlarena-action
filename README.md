# mlarena-action

Submit to an [ML-Arena](https://ml-arena.com) challenge, or push a challenge or a
course, from a GitHub Actions run.

- **A course** is pushed with **its course key**: a secret of the repository,
  `MLARENA_COURSE_KEY`, created in the course's *Settings › GitHub*. The key
  belongs to the course, not to whoever triggered the run, and pushes that
  course only.
- **A submission**, and **an open challenge**, need no secret: the job
  proves who it is with GitHub's OIDC token and acts for the ML-Arena account
  linked to the GitHub user who triggered it.

`v2` is the current version. A workflow still on `@v1` moves to `@v2`: `v1` stays as
it was, its `submit` takes no sub-folder and the platform refuses its `course-push`.

```yaml
on:
  push:
    tags: ["submission-*"]
permissions:
  id-token: write   # lets the job prove its identity to ML-Arena
  contents: read
jobs:
  submit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ml-arena/mlarena-action@v2
        with:
          command: submit
          challenge: lunar-lander-v3
          files: agent.py
```

## One-time setup

**A course** (`course-push`):

1. In the course's **Settings › GitHub**, connect the repository and **create a
   key** (it is shown once).
2. In the repository, **Settings → Secrets and variables → Actions → New
   repository secret**: name `MLARENA_COURSE_KEY`, value the key.
3. Give the step `env: MLARENA_COURSE_KEY: ${{ secrets.MLARENA_COURSE_KEY }}`.
   The job needs `contents: read` only: no `id-token` permission.

A key expires (30, 90 or 365 days) and is revoked when its creator leaves the
course's staff, when the course goes back to console editing or is archived. To
rotate: create a second key, replace the secret, check one green run, revoke the
old key.

**A submission or an open challenge** (`submit`, `challenge-push`):

1. On ML-Arena, open your **Profile** and **connect your GitHub account**.
2. A repository you own needs nothing more. For any other repository (an
   organisation's, a teammate's), add it under **Profile → Trusted repositories**.
3. Give the job `permissions: id-token: write` (and `contents: read` for the checkout).

Only runs triggered by `push`, `workflow_dispatch` or `release` are accepted. A
`pull_request` run is refused, so a fork cannot act for you. A course workflow
has no `pull_request` trigger either: a check without changes is *Run workflow*
with `dry_run`.

## Commands

| `command` | What it does | Ready-made repository |
|---|---|---|
| `submit` | Creates a submission, uploads `files` or the whole `directory`, deploys it and waits for the result. | [template-agent](https://github.com/ml-arena/template-agent) |
| `challenge-push` | Replaces the files of an open challenge with the repository's (`env.py`, `challenge.toml`, `overview.md`, …). A course's challenges are folders of its course repository. | [template-challenge](https://github.com/ml-arena/template-challenge) |
| `course-push` | Updates the course of the key from `course.yaml`, its lessons and its `challenges/` folders. While the course is *connecting* the push is a plan; once it is edited on GitHub, every push applies. | [template-course](https://github.com/ml-arena/template-course), or an existing course exported as a folder (Studio → the course's Settings › GitHub → *Download the course*) |

```yaml
      - uses: ml-arena/mlarena-action@v2
        with:
          command: challenge-push
          challenge: my-challenge
```

```yaml
permissions:
  contents: read
jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ml-arena/mlarena-action@v2
        env:
          MLARENA_COURSE_KEY: ${{ secrets.MLARENA_COURSE_KEY }}
        with:
          command: course-push
```

An agent with packages is a folder, `agent.py` at its root: leave `files` out and
name the folder with `directory`. Every file keeps its path. Give the agent a
folder of its own rather than the repository's root: all of it is submitted, except
`.git`, `.venv`, `node_modules`, caches and system files.

```yaml
      - uses: ml-arena/mlarena-action@v2
        with:
          command: submit
          challenge: lunar-lander-v3
          directory: my_bot   # my_bot/agent.py, my_bot/my_agent/policy.py
```

One repository can hold several challenges or courses, one folder each: give each
its own step, or one matrix job, with `path` set to its folder. Each course has its
own key, so its own secret:

```yaml
jobs:
  push:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - course: ml-practice
            secret_name: MLARENA_COURSE_KEY_ML_PRACTICE
          - course: deep-learning
            secret_name: MLARENA_COURSE_KEY_DEEP_LEARNING
    steps:
      - uses: actions/checkout@v7
      - uses: ml-arena/mlarena-action@v2
        env:
          MLARENA_COURSE_KEY: ${{ secrets[matrix.secret_name] }}
        with:
          command: course-push
          path: ${{ matrix.course }}
```

## Inputs

| Input | Commands | Default | Meaning |
|---|---|---|---|
| `command` | | required | `submit`, `challenge-push` or `course-push` |
| `challenge` | submit, challenge-push | | The challenge's slug (`ml-arena.com/challenges/<slug>`) or id |
| `files` | submit | the whole `directory`, sub-folders included (a file challenge: its one file) | Files to upload, separated by spaces or new lines (no file name with a space), relative to `directory`. Each is stored under its base name (on a file challenge, under the name it expects) |
| `directory` | all | `.` | The folder that holds the submission files, the challenge or the course |
| `path` | challenge-push, course-push | | Sub-folder of `directory` that holds the challenge or the course, when one repository holds several |
| `name` | submit | the tag, else `gh-<sha7>` | The submission's name (40 characters at most) |
| `runtime` | submit | the challenge's | Agent runtime image, by name (`python`, `sklearn`, `torch`…) |
| `deploy` | submit | `true` | `false` uploads without deploying |
| `wait` | submit | `true` | Wait for the deploy to settle; the job fails if the deploy failed |
| `timeout` | submit | 30 minutes | With `wait`: the seconds after which the job stops waiting and fails. The submission keeps running |
| `allow-same-commit` | submit | `false` | Submit again a commit that already made a submission |
| `dry-run` | challenge-push, course-push | `false` | Validate and report, change nothing (a course that is *connecting* is always a plan) |
| `prune` | course-push | `false` | Delete the lessons that left `course.yaml`, with their students' progress |
| `sdk-version` | all | `4.48.0` | `mlarena-sdk` version, or a full pip requirement |
| `base-url` | all | `https://ml-arena.com` | The platform's URL |
| `audience` | all | `base-url` | OIDC audience (and the links' public URL), for a deployment whose public URL is not its API URL |
| `python-version` | all | `3.12` | Empty skips `actions/setup-python` (self-hosted runner with its own `python`) |

`course-push` also reads the step's environment: `MLARENA_COURSE_KEY` (the course's
key), or `MLARENA_API_KEY` (a personal author key, for a course edited in the
console). With neither, or with `MLARENA_COURSE_KEY` empty (the secret is missing),
the step stops before any request.

An input the command does not take is an error, not ignored.

## What the job shows

- The **step summary** has the result: the submission and its score with a link,
  or the list of what the push changed.
- A refusal (quota reached, invalid `env.py`, unknown lesson file, a revoked or
  expired course key…) fails the job with the platform's message as an error
  annotation and in the log. Every push of a course key, refused ones included,
  is listed in the course's *Settings › GitHub*.
- Running the same commit twice does not submit twice: the second run reports the
  existing submission and succeeds.

## Outputs

| Output | Commands | Value |
|---|---|---|
| `url` | all | The page of the submission, the challenge or the course |
| `submission-id` | submit | The submission's id (the existing one when the commit was already submitted) |
| `status` | submit | The submission's status when the step ended (`active`, `deploy_queue`, `upload_validated`…) |
| `already-submitted` | submit | `true` when this commit had already made a submission and nothing new was created, else `false` |
| `score` | submit | The submission's score, when `wait` produced one; empty otherwise |
| `env-changed` | challenge-push | `true` when the challenge's environment files differ from the ones before, else `false` |
| `course-slug` | course-push | The course's slug |

A step that fails sets no output, except `challenge-push` on an `env.py` that
does not pass the structural check: the bundle was applied, so `url` and
`env-changed` are set.

```yaml
      - uses: ml-arena/mlarena-action@v2
        id: submit
        with:
          command: submit
          challenge: lunar-lander-v3
          files: agent.py
      - run: echo "Submission ${{ steps.submit.outputs.submission-id }} scored ${{ steps.submit.outputs.score }}"
```

## How it works

It installs [`mlarena-sdk`](https://pypi.org/project/mlarena-sdk/) and runs one
`mlarena` command. The same command works on a laptop with an API key:

```bash
pip install mlarena-sdk
export MLARENA_API_KEY=mlk_...
mlarena submit --challenge lunar-lander-v3 --files agent.py --wait
```

Set the `MLARENA_API_KEY` environment variable on the step to use a key instead of
OIDC (for example on a runner that cannot request an OIDC token). A course pushed
from a laptop takes its key the same way: `MLARENA_COURSE_KEY=mlc_... mlarena
course push .`; `mlarena course status` shows where the course is edited, its keys
and its last runs.

## Versions

| Tag | `course-push` | `submit`, `challenge-push` | Default `sdk-version` |
|---|---|---|---|
| `v2` | the course key (`MLARENA_COURSE_KEY`) | OIDC | `4.48.0` |
| `v1` (frozen) | OIDC, refused by the platform | OIDC | `4.22.0` |
