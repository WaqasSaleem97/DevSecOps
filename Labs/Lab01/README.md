# Lab 1: Application Vulnerability Scanning in GitLab CI

- **Application project:** Your own private GitLab project, seeded from the course Juice Shop repository
- **Execution:** GitLab Pipeline Editor for CI changes; your assigned Ubuntu server for cloning, local scans, and the Git hook
- **Submission directory:** `Labs/Lab01` in your coursework repository

Start with a CI pipeline that runs Yarn and builds an image. Then add caching, secret scanning, and static application security testing (SAST) one change at a time. All commands and file contents are below. The coursework repository holds the instructions; your **private GitLab project** is where you edit `.gitlab-ci.yml` and run the jobs.

Juice Shop is intentionally insecure. Keep it in a private lab, do not deploy it publicly, and do not send scans to network targets. Review only your authorized copy. Never use a real credential as a test fixture.

## Lab Objective

- Build and verify a GitLab pipeline, then observe what Yarn caching changes.
- Compare working-tree, history, and staged-change secret scans.
- Distinguish a blocking check, an advisory finding, and a scanner error.
- Keep registry credentials in GitLab CI/CD variables, not in YAML.
- Add njsscan and Semgrep and compare their coverage and reporting.

## Prerequisites

- Git, a terminal, and Docker Engine on your assigned Ubuntu server for Tasks 3–5 and the optional local check in Task 6.
- A blank private GitLab project and an instructor-approved Linux Docker runner. For `build_image`, use a runner that supports [TLS Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/), including the `/certs/client` volume or the GitLab-hosted equivalent. Do not change or enable privileged mode on a runner you do not administer.
- Your own private Docker Hub repository and a scoped write token **only** if you choose to publish a source image in Task 5.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Getting Started](#getting-started)
- [Task 1: Build the baseline CI pipeline](#task-1-build-the-baseline-ci-pipeline)
  - [Juice Shop compatibility: Dockerfile edits and fallback settings](#13-apply-the-legacy-compatibility-changes-when-needed)
- [Task 2: Cache Yarn dependencies](#task-2-cache-yarn-dependencies)
- [Task 3: Scan locally with Gitleaks](#task-3-scan-locally-with-gitleaks)
- [Task 4: Add Gitleaks in GitLab and test a pre-commit hook](#task-4-add-gitleaks-in-gitlab-and-test-a-pre-commit-hook)
- [Task 5: Triage findings and protect CI variables](#task-5-triage-findings-and-protect-ci-variables)
- [Task 6: Add njsscan and Semgrep](#task-6-add-njsscan-and-semgrep)
- [Final Submission Checklist](#final-submission-checklist)

## Screenshot Rules

**Exam evaluation questions screenshots are not graded.**

1. For terminal steps, show your `YourGitHubUsername@ubuntu` prompt, the command, and its output. For GitLab steps, show the pipeline or job and the address bar; include the terminal prompt beside the browser when practical.
2. Save your own evidence in `Labs/Lab01/screenshots/` using the exact names below. Capture readable output from each task.
3. Use counts, status, and redacted metadata. Do not capture token values, private keys, flagged source lines, full reports, or a credential entry form with a value visible.
4. If a runner or legacy dependency blocks a step, document the exact failed or queued job and the reason. Do not claim a skipped job or fallback was a successful cache test or source build.

### Required Screenshot Filenames

Lab 1 requires these 13 guided-task screenshots. Save them inside `Labs/Lab01/screenshots/`:

```text
task1_clone_and_version.png
task1_baseline_pipeline.png
task2_cache_save_restore.png
task3_local_secret_scan.png
task3_history_scan.png
task4_gitleaks_ci.png
task4_hook_blocks.png
task4_hook_allows.png
task5_triage.png
task5_ci_variable_metadata.png
task6_njsscan_warning_policy.png
task6_semgrep_summary.png
task6_final_pipeline.png
```

## Getting Started

### 0.1 Clone the exact course starter on Ubuntu

Run this from a directory that does not already contain a `juice-shop` or `juice-shop-lab` folder:

```bash
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
cd juice-shop
git rev-parse HEAD
git ls-files yarn.lock
git show HEAD:package.json | grep -E '"(version|node|test)"'
```

The reference revision is `86c3d408bd0bba65a573185d9ebe115638e64e2b`: Juice Shop `14.5.1`, Node engine `14 - 19`, no tracked `yarn.lock`, and the root `test` script only prints a message. Set the path now so you can run the working-tree scan before uploading if needed:

```bash
export COURSE_CLONE="$PWD"
```

If the default branch has moved, check out the reference revision in the clone before seeding the lab:

```bash
git switch -c appscan-lab 86c3d408bd0bba65a573185d9ebe115638e64e2b
```

Keep the original clone for the Git history scan. Do not push to the course project.

### 0.2 Seed your private GitLab project once

In GitLab, create a **blank private project**, for example `juice-shop-lab`. Do not initialize it with a README. If Auto DevOps is enabled for the project, turn it off under **Settings → CI/CD** so the pipeline below is the one that runs. Check the project URL in the address bar. Before uploading a changed or unfamiliar snapshot, run the redacted working-tree scan in [Task 3.1](#31-scan-the-current-files) and review the findings privately. Do not upload real or unverified credentials. If GitLab blocks the push, resolve the reported issue with the instructor; do not bypass push protection.

In Ubuntu, while inside the original clone, run the following. Replace `YOUR_NAMESPACE` with your own GitLab user or group before the `git remote add` line. Use your normal GitLab Git authentication; do not put a token in the remote URL.

```bash
cd "$COURSE_CLONE"
mkdir ../juice-shop-lab
git archive HEAD -- . ':(exclude).gitlab-ci.yml' ':(exclude).gitlab' \
  ':(exclude).github/workflows' ':(exclude).zap' | tar -x -C ../juice-shop-lab
cd ../juice-shop-lab
export LAB_REPO="$PWD"
git init -b main
git add --all
git commit -m "Seed private lab from course Juice Shop snapshot"
git remote add origin https://gitlab.com/YOUR_NAMESPACE/juice-shop-lab.git
git remote -v
git push -u origin main
```

This gives GitLab the same source snapshot without the old history or automation. If you open a new terminal later, set `COURSE_CLONE` and `LAB_REPO` again to the absolute paths of these two directories.

### 0.3 Use the same GitLab edit-and-check loop each time

1. Go to your private project → **Build → Pipeline editor**. Work on `main` for this disposable lab. If branch policy requires a merge request, commit to a branch and merge through the approved workflow, then check the `main` pipeline.
2. In **Edit**, create or change only the YAML indicated in the current step. Check indentation and use **Validate → Validate pipeline** before committing. The other jobs stay in the same file.
3. Commit with the message shown under the step. Open **Build → Pipelines**, select the run for that commit, and open the named job. Check its status and logs before moving on.

Use **Code → Repository** for ordinary files such as `Dockerfile.reference`. Git commands in Tasks 3–5 are for local exercises; they do not replace the browser edits to your pipeline.

## Task 1: Build the baseline CI pipeline

### 1.1 Add `Dockerfile.reference` in GitLab

Under **Code → Repository**, create `Dockerfile.reference` at the repository root. Paste this and commit as `Add legacy reference image`:

```dockerfile
FROM bkimminich/juice-shop:v14.5.1
```

The reference wrapper uses the [prebuilt 14.5.1 tag](https://hub.docker.com/r/bkimminich/juice-shop/tags?page=2). It does not contain your source changes. The runner can still build/tag an image and the scanners later read your own checked-out source. Do not run or expose the reference application in this lab.

### 1.2 Create `.gitlab-ci.yml` in the Pipeline Editor

For this step only, paste the entire initial file:

```yaml
stages: [test, build]

yarn_test:
  stage: test
  image: node:18.20.8-bullseye
  variables:
    CYPRESS_INSTALL_BINARY: '0'
  script:
    - |
      case "${JUICE_SHOP_INSTALL_MODE:-dependencies}" in
        dependencies)
          if [ -f yarn.lock ]; then set -- --frozen-lockfile; else set --; fi
          yarn install "$@" --ignore-scripts --ignore-optional --non-interactive
          ;;
        placeholder-only)
          echo 'Dependency install skipped; this is a CI wiring check only.'
          ;;
        *) echo 'Invalid JUICE_SHOP_INSTALL_MODE' >&2; exit 2 ;;
      esac
    - yarn test

build_image:
  stage: build
  image: docker:28.5.2-cli
  services:
    - name: docker:28.5.2-dind
      alias: docker
      variables:
        HEALTHCHECK_TCP_PORT: '2376'
  variables:
    DOCKER_HOST: 'tcp://docker:2376'
    DOCKER_TLS_CERTDIR: '/certs'
    DOCKER_TLS_VERIFY: '1'
    DOCKER_CERT_PATH: '/certs/client'
  script:
    - docker info
    - |
      case "${JUICE_SHOP_BUILD_MODE:-reference}" in
        source)
          local_image="juice-shop-source:$CI_COMMIT_SHORT_SHA"
          docker build --tag "$local_image" .
          ;;
        reference)
          local_image="juice-shop-reference:$CI_COMMIT_SHORT_SHA"
          docker build --pull --file Dockerfile.reference --tag "$local_image" .
          ;;
        *) echo 'Invalid JUICE_SHOP_BUILD_MODE' >&2; exit 2 ;;
      esac
      docker image inspect "$local_image" --format '{{ .Id }}'
```

Validate and commit as `Add baseline Yarn and image jobs`. **Check:** GitLab shows `yarn_test` before `build_image`. `yarn test` prints `running tests...`; that is the placeholder, not a full test suite. `build_image` should show an image ID and, by default, the `juice-shop-reference` tag. Nothing is pushed to a registry yet. If the Docker connection fails, check the runner, the `docker` service alias, port `2376`, and the TLS volume. If the job queues, check whether the project has a compatible runner and matching tags.

### 1.3 Apply the legacy compatibility changes when needed

**Juice Shop compatibility:** Use this section for the course's `14.5.1` checkout. The source build pins both Dockerfile stages to the same Debian family and pins the TypeScript helpers. If the source still does not build, the reference image and placeholder test below let you continue the lab; neither proves the source build works.

The jobs already pin Node `18.20.8`; you do not need to downgrade Node on your Ubuntu server. [Node 18 is end-of-life](https://nodejs.org/en/about/previous-releases). Use it only on the isolated lab runner. The Yarn job skips lifecycle scripts and optional packages; the full application build is still a separate job.

**For a source build:** Open the original `Dockerfile` in GitLab's Web Editor and make the three edits below. Leave the other lines unchanged; do not edit `Dockerfile.reference` for this step.

1. Replace the first `FROM` line, keep `COPY` and `WORKDIR`, and replace `RUN npm i -g typescript ts-node` with the `ENV` and pinned install below. The start of the Dockerfile should now read:

   ```dockerfile
   FROM node:18.20.8-bullseye AS installer
   COPY . /juice-shop
   WORKDIR /juice-shop
   ENV CYPRESS_INSTALL_BINARY=0
   RUN npm i -g typescript@4.6.4 ts-node@10.9.2
   ```

2. Replace the **second** `FROM` line:

   ```dockerfile
   FROM node:18.20.8-bullseye-slim
   ```

3. Replace the final `CMD` line:

   ```dockerfile
   CMD ["node", "/juice-shop/build/app.js"]
   ```

Commit as `Pin the legacy source build runtime`. Under **Settings → CI/CD → Variables**, add `JUICE_SHOP_BUILD_MODE` with value `source`, then start a **new** `main` pipeline from **Build → Pipelines → New pipeline** so the variable is picked up. Check the `juice-shop-source` image ID. If the build still fails on package resolution, native compilation, or the old frontend, record the first meaningful error and change the value to `reference` (or remove the variable) before starting another pipeline. The reference path is a way to continue the lab, not a fix for the source build.

**If the Yarn job cannot resolve old dependencies:** Add the project variable `JUICE_SHOP_INSTALL_MODE` with value `placeholder-only`, then start a new pipeline. It skips dependency installation and the Task 2 cache writer; only the `yarn test` wiring is checked. Remove the variable to retry the full install. A maintained migration is a separate exercise: use a supported [upstream Juice Shop release](https://github.com/juice-shop/juice-shop/releases/tag/v20.5.0) and its documented Node version, dependencies, lockfiles, and Dockerfile together.

**Screenshot Required:** `task1_clone_and_version.png`, `task1_baseline_pipeline.png`.

## Task 2: Cache Yarn dependencies

### 2.1 Add the cache stage and update the two Yarn jobs

In `.gitlab-ci.yml`, replace only the `stages` declaration with:

```yaml
stages: [cache, test, build]
```

Replace the complete `yarn_test` job from Task 1 with the following block. Leave `build_image` unchanged. The indented `cache` mappings belong to the jobs; `.yarn_defaults`, `create_cache`, and `yarn_test` all start at the left margin.

```yaml
.yarn_defaults:
  image: node:18.20.8-bullseye
  variables:
    CYPRESS_INSTALL_BINARY: '0'
  cache: &yarn_cache
    key:
      files: [package.json, yarn.lock]
    paths: [.yarn-cache/]

create_cache:
  extends: .yarn_defaults
  stage: cache
  rules:
    - if: '$JUICE_SHOP_INSTALL_MODE == "placeholder-only"'
      when: never
    - when: on_success
  cache:
    <<: *yarn_cache
    policy: pull-push
  script:
    - |
      if [ -f yarn.lock ]; then set -- --frozen-lockfile; else set --; fi
      yarn install "$@" --ignore-scripts --ignore-optional --non-interactive --cache-folder .yarn-cache

yarn_test:
  extends: .yarn_defaults
  stage: test
  cache:
    <<: *yarn_cache
    policy: pull
  script:
    - |
      case "${JUICE_SHOP_INSTALL_MODE:-dependencies}" in
        dependencies)
          if [ -f yarn.lock ]; then set -- --frozen-lockfile; else set --; fi
          yarn install "$@" --ignore-scripts --ignore-optional --non-interactive --cache-folder .yarn-cache
          ;;
        placeholder-only)
          echo 'Dependency install skipped; this is a CI wiring check only.'
          ;;
        *) echo 'Invalid JUICE_SHOP_INSTALL_MODE' >&2; exit 2 ;;
      esac
    - yarn test
```

Validate and commit as `Cache Yarn downloads before testing`. **Check:** `create_cache` saves/uploads the cache, then `yarn_test` checks/restores the same key. Compare a cold and warm run on a runner that shares a cache between jobs. If `placeholder-only` was necessary, capture the failed dependency install and explain why the writer was skipped.

The recording cached `node_modules/`, `.yarn`, and `yarn.lock`. Here you cache downloads only, rather than moving installed modules across runners. GitLab uses the available manifest for the key when the lockfile is missing. If you have an instructor-reviewed lockfile, commit it and the shell automatically uses `--frozen-lockfile`. The longer first pipeline can include the cost of warming the cache; Docker layer caching is separate.

**Screenshot Required:** `task2_cache_save_restore.png`.

## Task 3: Scan locally with Gitleaks

The working-tree versus history comparison belongs on Ubuntu because the private GitLab project starts from a single snapshot. Use the original clone; it has the course history. Neither command runs the application. They use the current image's `dir` and `git` subcommands instead of the recording's older `detect --source` syntax.

### 3.1 Scan the current files

```bash
cd "$COURSE_CLONE"
export GITLEAKS_IMAGE=ghcr.io/gitleaks/gitleaks:v8.24.2
docker pull "$GITLEAKS_IMAGE"
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
  "$GITLEAKS_IMAGE" dir --redact=100 /repo
printf 'Directory scan exit: %s\n' "$?"
```

### 3.2 Compare the result with Git history

```bash
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
  "$GITLEAKS_IMAGE" git --redact=100 /repo
printf 'History scan exit: %s\n' "$?"
```

**Check:** Record the scope, count, and exit status, not matched strings. Findings can change with source history and scanner versions. Removing a value from a file does not remove it from previous commits. If an exposure is real, revoke or rotate the credential, assess access, and coordinate any cleanup with the owner. Do not rewrite the course history.

**Screenshot Required:** `task3_local_secret_scan.png`, `task3_history_scan.png`.

## Task 4: Add Gitleaks in GitLab and test a pre-commit hook

### 4.1 Add a blocking Gitleaks job in GitLab

In the Pipeline Editor, insert the following top-level job **above `build_image:`**. Keep both Yarn jobs. `GIT_DEPTH: '0'` fetches the private project's available history; it does not recover the original course history.

```yaml
gitleaks:
  stage: test
  allow_failure: false
  image:
    name: ghcr.io/gitleaks/gitleaks:v8.24.2
    entrypoint: ['']
  variables:
    GIT_DEPTH: '0'
  script:
    - git config --global --add safe.directory "$CI_PROJECT_DIR"
    - gitleaks git --redact=100 --report-format json --report-path gitleaks-report.json .
  artifacts:
    when: always
    expire_in: 1 day
    access: maintainer
    paths: [gitleaks-report.json]
```

Validate and commit as `Add blocking Gitleaks job`. **Check:** review the job log. On the seeded baseline, a finding returns nonzero and blocks `build_image`. A runner or scanner setup error can also fail the job; look for the findings count before treating the failure as evidence. Keep the report private and capture only the status and summary.

### 4.2 Install the hook in a disposable local checkout

Local hooks are not tracked files and cannot be installed by committing to GitLab. For this exercise create a scratch clone without a push remote:

```bash
lab_hook_root=$(mktemp -d)
git clone --no-hardlinks "$LAB_REPO" "$lab_hook_root/juice-hook"
cd "$lab_hook_root/juice-hook"
git remote remove origin
git config --local user.name 'DevSecOps Lab'
git config --local user.email 'student@example.invalid'
git config --local core.hooksPath .git/hooks
ls -l .git/hooks/pre-commit*
```

In the scratch repository, make a file named `.gitleaks.toml` with the content below. The extra rule matches only an invented classroom marker. It leaves the default rules in place.

```toml
[extend]
useDefault = true

[[rules]]
id = 'devsecops-lab-marker'
description = 'Synthetic classroom marker; no service accepts it'
regex = '''DEMO_ONLY_[A-Z0-9]{12}'''
keywords = ['DEMO_ONLY_']
```

Create `.git/hooks/pre-commit` (no `.sample` extension) with the following contents:

```sh
#!/bin/sh
set -eu

project_root=$(git rev-parse --show-toplevel)
exec docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$project_root,target=/repo,readonly" -w /repo \
  ghcr.io/gitleaks/gitleaks:v8.24.2 git --pre-commit --staged --redact=100 /repo
```

```bash
chmod +x .git/hooks/pre-commit
ls -l .git/hooks/pre-commit
```

The hook checks the staged diff, not all history, so existing training findings do not block every unrelated commit. GitLab CI is still needed because `.git/hooks` is local to each checkout.

### 4.3 Verify the blocked commit and the clean commit

```bash
printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > lab-marker.txt
git add -- .gitleaks.toml lab-marker.txt
git rev-parse --short HEAD
git commit -m "Exercise the lab marker check"
git rev-parse --short HEAD
```

**Check:** the hook reports a finding and `HEAD` is unchanged. Then replace the marker and stage it again:

```bash
printf '%s\n' 'No credentials in this file.' > lab-marker.txt
git add -- lab-marker.txt
git commit -m "Commit clean classroom fixture"
git log -1 --oneline
cd "$LAB_REPO"
```

**Check:** the second commit succeeds. In your report, distinguish local `pre-commit`, `pre-push`, and `pre-rebase` hooks from server-side `pre-receive`, `update`, and `post-receive` hooks. Do not push the disposable checkout.

**Screenshot Required:** `task4_gitleaks_ci.png`, `task4_hook_blocks.png`, `task4_hook_allows.png`.

## Task 5: Triage findings and protect CI variables

### 5.1 Change Gitleaks to observation mode

In the existing `gitleaks` job in GitLab, change only `allow_failure: false` to:

```yaml
  allow_failure: true
```

Keep the two-space indentation. Validate and commit as `Record Gitleaks findings without blocking the training build`. **Check:** the job can still show an orange warning or a nonzero exit; `build_image` can run if the other required jobs pass. The finding did not turn into a pass. This is for the deliberately noisy lab baseline, not a default for production. For one private finding, record the rule ID, general location, and proposed disposition without copying the matched value or source line.

### 5.2 Verify a scoped exception with a synthetic positive control

On Ubuntu, create a scratch folder containing two files with the same inert marker:

```bash
triage_dir=$(mktemp -d)
printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > "$triage_dir/known-fixture.txt"
cp "$triage_dir/known-fixture.txt" "$triage_dir/positive-control.txt"
```

Create `lab-review.toml` inside that scratch folder with the following content. Do not add it to the GitLab project.

```toml
[extend]
useDefault = true

[[rules]]
id = 'devsecops-lab-marker'
description = 'Synthetic classroom marker; no service accepts it'
regex = '''DEMO_ONLY_[A-Z0-9]{12}'''
keywords = ['DEMO_ONLY_']

[[rules.allowlists]]
description = 'Review exception for this one inert file and one rule only'
paths = ['''(?:^|/)known-fixture\.txt$''']
```

```bash
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$triage_dir,target=/repo,readonly" -w /repo \
  ghcr.io/gitleaks/gitleaks:v8.24.2 dir --redact=100 \
  --config /repo/lab-review.toml /repo
```

**Check:** one match remains, from `positive-control.txt`. The example is not permission to exclude all tests, bypass a detector for a real credential, or turn off the default rules. In a real review, identify the owner and set a review date.

### 5.3 Define registry variable names in GitLab

Go to **Settings → CI/CD → Variables**. The registry step uses `DOCKER_USER` (your Docker Hub username), `DOCKER_PASS` (a scoped Docker Hub write token), and `IMAGE_NAME` (the private Docker Hub image repository as `namespace/repository`). To show the setup without publishing, show the variable names in an empty form or use an inert record with its value hidden. Do not enter a real token unless you have an approved private registry and intend to use the optional publish step. A real token must be **Masked and hidden** when available and **Protected**. Protect the default branch, and restrict who can edit the pipeline and its variables. Masking is not a substitute for reviewing commands that can read the variable.

### 5.4 Add the guarded publish step in GitLab

In `build_image`, append this second block to its existing `script:` list, **after** the `docker image inspect` block. The `- |` aligns with `- docker info`. Do not add another `script:` key. Use `source` mode and your own private repository only if you intend to publish. Otherwise leave `IMAGE_NAME` unset.

```yaml
    - |
      if [ "${JUICE_SHOP_BUILD_MODE:-reference}" = source ] &&
         [ "${CI_COMMIT_BRANCH:-}" = "$CI_DEFAULT_BRANCH" ] &&
         [ "${CI_COMMIT_REF_PROTECTED:-false}" = true ] &&
         [ -n "${IMAGE_NAME:-}" ]; then
        : "${DOCKER_USER:?Set the Docker Hub username in CI/CD variables}"
        : "${DOCKER_PASS:?Set the Docker Hub write token in CI/CD variables}"
        export DOCKER_CONFIG="$(mktemp -d)"
        trap 'docker logout >/dev/null 2>&1 || true' EXIT
        printf '%s' "$DOCKER_PASS" | docker login --username "$DOCKER_USER" --password-stdin
        docker tag "juice-shop-source:$CI_COMMIT_SHORT_SHA" "$IMAGE_NAME:$CI_COMMIT_SHORT_SHA"
        docker push "$IMAGE_NAME:$CI_COMMIT_SHORT_SHA"
      else
        echo 'Registry publish skipped: requires a source image, protected default branch, and IMAGE_NAME.'
      fi
```

Validate and commit as `Use protected variables for optional registry push`. **Check:** with reference mode or no `IMAGE_NAME`, the log shows that publishing was skipped. If you purposely enable it, verify the commit tag on your private Docker Hub Tags page. Never publish the intentionally insecure lab application to a public repository or deploy it publicly. If a credential was previously committed, rotate it; moving it to a variable does not erase older exposure.

**Screenshot Required:** `task5_triage.png`, `task5_ci_variable_metadata.png`.

## Task 6: Add njsscan and Semgrep

### 6.1 Add njsscan and observe the default exit

Insert this top-level job between `gitleaks` and `build_image` in the Pipeline Editor. The job analyzes the checked-out code. There is no running service to scan. Keep the first run without `--exit-warning`.

```yaml
njsscan:
  stage: test
  allow_failure: true
  image: python:3.12-slim
  before_script:
    - python -m pip install --no-cache-dir 'njsscan==1.0.2'
  script:
    - |
      scan_status=0
      njsscan --json -o njsscan-report.json . || scan_status=$?
      python - <<'PY'
      import json
      with open('njsscan-report.json', encoding='utf-8') as report:
          data = json.load(report)
      for group in ('nodejs', 'templates'):
          for rule, finding in sorted(data.get(group, {}).items()):
              print(rule, finding.get('metadata', {}).get('severity', 'UNKNOWN'))
      errors = data.get('errors', [])
      print(f'Scanner errors: {len(errors)}')
      if errors:
          raise SystemExit(2)
      PY
      printf 'njsscan exit: %s\n' "$scan_status"
      exit "$scan_status"
  artifacts:
    when: always
    expire_in: 1 day
    access: maintainer
    paths: [njsscan-report.json]
```

Validate and commit as `Add njsscan with default warning policy`. **Check:** the course baseline reports the `node_md5` warning. A warning by itself leaves the default exit status `0`. Review the restricted artifact yourself and do not submit its raw contents.

### 6.2 Make njsscan return nonzero on warnings

Replace only the command line beginning `njsscan --json` **inside** the existing `- |` script block. Leave the surrounding status capture and summary intact:

```yaml
      njsscan --exit-warning --json -o njsscan-report.json . || scan_status=$?
```

Validate and commit as `Report njsscan warnings with a nonzero exit`. **Check:** the same warning now produces exit `1`. With `allow_failure: true`, the pipeline can proceed. This two-run comparison separates the scanner's exit policy from GitLab's job policy.

### 6.3 Add Semgrep in the same `test` stage

Insert this top-level job below `njsscan` and above `build_image`. Leave the other jobs and the existing `stages` list unchanged.

```yaml
semgrep:
  stage: test
  allow_failure: true
  image:
    name: semgrep/semgrep:1.172.0
    entrypoint: ['']
  script:
    - |
      scan_status=0
      semgrep scan --disable-version-check --metrics=off --config p/javascript --error \
        --json --output semgrep-report.json . || scan_status=$?
      python3 - <<'PY'
      import json
      with open('semgrep-report.json', encoding='utf-8') as report:
          data = json.load(report)
      print(f"Findings: {len(data.get('results', []))}")
      print(f"Scanned files: {len(data.get('paths', {}).get('scanned', []))}")
      print(f"Reported scanner errors: {len(data.get('errors', []))}")
      PY
      printf 'Semgrep exit: %s\n' "$scan_status"
      exit "$scan_status"
  artifacts:
    when: always
    expire_in: 1 day
    access: maintainer
    paths: [semgrep-report.json]
```

Validate and commit as `Add JavaScript SAST with Semgrep`. **Check:** use the job summary for the findings and scanned-file counts. Review rule IDs and coverage gaps privately without copying any flagged source lines. `--error` returns nonzero for a match; `allow_failure` lets the other work continue. A download/parse error is not a clean scan. This Community Edition job uses `semgrep scan --config p/javascript` without a Semgrep account instead of the recording's `SEMGREP_RULES` and `semgrep ci` settings. The runner needs outbound access to the public Semgrep rules registry for this step.

Use **Visualize** or the finished pipeline graph to confirm the final layout:

| Stage | Expected jobs | What to verify |
| --- | --- | --- |
| `cache` | `create_cache` | Saves the download cache; skipped in `placeholder-only` mode. |
| `test` | `yarn_test`, `gitleaks`, `njsscan`, `semgrep` | The four jobs share the stage; concurrency depends on runner capacity. The three scans retain private reports on findings. |
| `build` | `build_image` | Runs when required jobs pass. It pushes only if the Task 5 conditions are met. |

### 6.4 Optional: verify a safe fix with a standalone rule

In a new local scratch directory, make `lab-rule.yml` and `lab-digest.js` with these contents. This is a public-label digest example, not a password example or an exercise against the lab app.

```yaml
rules:
  - id: lab-weak-md5
    languages: [javascript]
    severity: WARNING
    message: Use a modern hash for the lab's build-label digest.
    pattern: $CRYPTO.createHash('md5')
```

```javascript
const crypto = require('node:crypto');
crypto.createHash('md5').update('public-build-label').digest('hex');
```

Run the versioned Semgrep image from that scratch directory:

```bash
docker pull semgrep/semgrep:1.172.0
docker run --rm --network none --entrypoint semgrep \
  --mount "type=bind,source=$PWD,target=/src,readonly" -w /src \
  semgrep/semgrep:1.172.0 scan --disable-version-check --metrics=off \
  --config lab-rule.yml --error --no-git-ignore lab-digest.js
printf 'Semgrep exit: %s\n' "$?"
```

Change `md5` to `sha256` in `lab-digest.js` and repeat the scan command. **Check:** exit `1` becomes `0`. Do not add the exercise file to the application repo. For real password storage, use an approved password hashing scheme instead of either digest here.

**Screenshot Required:** `task6_njsscan_warning_policy.png`, `task6_semgrep_summary.png`, `task6_final_pipeline.png`.

## Final Submission Checklist

- [ ] Save `Lab1_Solution.pdf`, `gitlab-ci.final.yml`, and the `screenshots/` directory inside your own coursework repository's `Labs/Lab01/`. Export `gitlab-ci.final.yml` from the final `.gitlab-ci.yml` in GitLab, without any credential values.
- [ ] In the PDF, include the 13 screenshots or documented blockers. State whether the build used source or reference mode, and whether dependency caching ran or was skipped.
- [ ] Explain one redacted finding, the two njsscan exits, and one remaining coverage gap. Link to the private GitLab pipeline only through the approved grading channel.
- [ ] Do not submit the application clone, synthetic marker files, raw reports, credential values, or actual credential screenshots. Keep the application private and undeployed.

## Official References

- [Course Juice Shop repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) and [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- GitLab: [Pipeline Editor](https://docs.gitlab.com/ci/pipeline_editor/), [Web Editor](https://docs.gitlab.com/user/project/repository/web_editor/), [YAML](https://docs.gitlab.com/ci/yaml/), [caching](https://docs.gitlab.com/ci/caching/), [Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/), and [CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [Git hooks](https://git-scm.com/docs/githooks), [Gitleaks](https://github.com/gitleaks/gitleaks), [njsscan](https://github.com/ajinabraham/njsscan), and [Semgrep CLI](https://semgrep.dev/docs/cli-reference)
- [Docker login](https://docs.docker.com/reference/cli/docker/login/) and [Node.js release status](https://nodejs.org/en/about/previous-releases)
