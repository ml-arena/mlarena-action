# mlarena-action

Submit to an [ML-Arena](https://ml-arena.com) challenge, or push a challenge or a
course, from a GitHub Actions run. There is **no secret to store**: the job proves
who it is with GitHub's OIDC token and acts for the ML-Arena account linked to the
GitHub user who triggered it.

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
      - uses: ml-arena/mlarena-action@v1
        with:
          command: submit
          challenge: lunar-lander-v3
          files: agent.py
```

## One-time setup

1. On ML-Arena, open your **Profile** and **connect your GitHub account**.
2. A repository you own needs nothing more. For any other repository (an
   organisation's, a teammate's), add it under **Profile → Trusted repositories**.
3. Give the job `permissions: id-token: write` (and `contents: read` for the checkout).

Only runs triggered by `push`, `workflow_dispatch` or `release` are accepted. A
`pull_request` run is refused, so a fork cannot act for you.

## Commands

| `command` | What it does | Ready-made repository |
|---|---|---|
| `submit` | Creates a submission, uploads `files`, deploys it and waits for the result. | [template-agent](https://github.com/ml-arena/template-agent) |
| `challenge-push` | Replaces the challenge's files with the repository's (`env.py`, `challenge.toml`, `overview.md`, …). | [template-challenge](https://github.com/ml-arena/template-challenge) |
| `course-push` | Creates or updates a course from `course.yaml` and its markdown. | [template-course](https://github.com/ml-arena/template-course), or an existing course exported as a folder (Studio → the course's Settings → *Download as a folder (.zip)*) |

```yaml
      - uses: ml-arena/mlarena-action@v1
        with:
          command: challenge-push
          challenge: my-challenge
```

```yaml
      - uses: ml-arena/mlarena-action@v1
        with:
          command: course-push
```

One repository can hold several challenges or courses, one folder each: give each
its own step, or one matrix job, with `path` set to its folder.

```yaml
jobs:
  push:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        course: [ml-practice, deep-learning]
    steps:
      - uses: actions/checkout@v7
      - uses: ml-arena/mlarena-action@v1
        with:
          command: course-push
          path: ${{ matrix.course }}
```

## Inputs

| Input | Commands | Default | Meaning |
|---|---|---|---|
| `command` | | required | `submit`, `challenge-push` or `course-push` |
| `challenge` | submit, challenge-push | | The challenge's slug (`ml-arena.com/challenges/<slug>`) or id |
| `files` | submit | every file of `directory` | Files to upload, separated by spaces or new lines, relative to `directory`. Uploads are flat: no sub-folder, no file name with a space |
| `directory` | all | `.` | The folder that holds the submission files, the challenge or the course |
| `path` | challenge-push, course-push | | Sub-folder of `directory` that holds the challenge or the course, when one repository holds several |
| `name` | submit | the tag, else `gh-<sha7>` | The submission's name (40 characters at most) |
| `runtime` | submit | the challenge's | Agent runtime image, by name (`python`, `sklearn`, `torch`…) |
| `deploy` | submit | `true` | `false` uploads without deploying |
| `wait` | submit | `true` | Wait for the deploy to settle; the job fails if the deploy failed |
| `timeout` | submit | 30 minutes | With `wait`: the seconds after which the job stops waiting and fails. The submission keeps running |
| `allow-same-commit` | submit | `false` | Submit again a commit that already made a submission |
| `dry-run` | challenge-push, course-push | `false` | Validate and report, change nothing |
| `prune` | course-push | `false` | Delete the lessons that left `course.yaml`, with their students' progress |
| `sdk-version` | all | `4.22.0` | `mlarena-sdk` version, or a full pip requirement |
| `base-url` | all | `https://ml-arena.com` | The platform's URL |
| `audience` | all | `base-url` | OIDC audience, for a deployment whose public URL is not its API URL |
| `python-version` | all | `3.12` | Empty skips `actions/setup-python` (self-hosted runner with its own `python`) |

An input the command does not take is an error, not ignored.

## What the job shows

- The **step summary** has the result: the submission and its score with a link,
  or the list of what the push changed.
- A refusal (quota reached, invalid `env.py`, unknown lesson file…) fails the job
  with the platform's message as an error annotation and in the log.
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
      - uses: ml-arena/mlarena-action@v1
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
OIDC (for example on a runner that cannot request an OIDC token).
