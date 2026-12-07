# Lab 1: Application Vulnerability Scanning in GitLab CI

Build the pipeline in your **own private GitLab project**, using the Juice Shop starter. Add one job or setting at a time. After each numbered edit, commit it and check the result before continuing. All code you need is inline below.

Use an instructor-approved Linux Docker runner. The image job requires [TLS Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/); Docker on your Ubuntu machine is only needed for the local exercises. Juice Shop is intentionally insecure: keep it private, do not deploy it, and scan only your authorized copy. Never use real secrets as test data.

## Lab Objective

- Build a GitLab pipeline, add a package cache, and check the result of each change.
- Compare secret checks on current files, Git history, staged changes, and CI.
- Keep registry credentials out of the YAML, and compare njsscan and Semgrep findings and exit statuses.

## Getting Started

Clone the exact course starter:

```bash
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
```

Use your own Git workflow to put the **current starter files only** in your own private GitLab repository. Keep the original clone for Task 3; do not mirror the course history or copy its older pipelines. Review the starter before uploading; if GitLab flags a value, verify it with the instructor before proceeding. Do not bypass push protection. The reference checkout is `86c3d40` (Juice Shop `14.5.1`); it has no root `.gitlab-ci.yml` or tracked `yarn.lock`. Start from the default branch, not a finished feature branch. If your project runs Auto DevOps without a CI file, turn it off for this lab.

For CI changes, use **Build → Pipeline editor** on your lab branch. Paste only the indicated block, then **Validate → Validate pipeline** and commit with the given message. Use **Build → Pipelines** to open the run for that commit. If your branch requires a merge request, follow your normal approval process and check the resulting default-branch pipeline. For `Dockerfile` changes, use **Code → Repository** and the Web Editor.

### How this lab follows the recording

The [course repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) retains the original series of changes. The table shows the order; use the current lab snippets below instead of copying historical YAML. The legacy examples used old image references and inline credential values, which this lab does not reproduce.

| Course commit | What changed | Where you do it |
| --- | --- | --- |
| `c68dd3f` | Initial source, before the CI file | Clone the starter |
| `9895d4b` | First CI file: Yarn test, Docker build, and registry push | Tasks 1.1–1.4; the optional push waits until Task 5 |
| `bda80de` | Added a cache writer and made the test job restore the cache | Tasks 2.1–2.2 |
| `f43b079` | Added a blocking Gitleaks CI job | Task 4.1; first try the local commands in Task 3 |
| `ea213ea` | Switched Gitleaks to advisory mode and removed the inline registry password | Tasks 5.1–5.4 |
| `1112c62` | Added njsscan with its default warning behavior | Task 6.1 |
| [`7047b91`](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/-/commit/7047b91fbde10e09d7ff538f0ab1673a39b90c26) | Added `--exit-warning` and Semgrep’s JavaScript scan | Tasks 6.2–6.3 |

The lab stops at that Semgrep checkpoint. Report aggregation, dependency scanning, and deployment are outside this lab. The local Git hook comes from the recording, not from a course commit: Git does not track `.git/hooks/`.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Task 1: Build the baseline CI pipeline](#task-1-build-the-baseline-ci-pipeline)
  - [Juice Shop compatibility and fallback](#13-prepare-the-legacy-dockerfile)
- [Task 2: Cache Yarn downloads](#task-2-cache-yarn-downloads)
- [Task 3: Scan locally with Gitleaks](#task-3-scan-locally-with-gitleaks)
- [Task 4: Add Gitleaks in CI and before a commit](#task-4-add-gitleaks-in-ci-and-before-a-commit)
- [Task 5: Triage findings and protect CI variables](#task-5-triage-findings-and-protect-ci-variables)
- [Task 6: Add njsscan and Semgrep](#task-6-add-njsscan-and-semgrep)
- [Final Submission Checklist](#final-submission-checklist)

## Screenshot Rules

**Exam evaluation questions screenshots are not graded.**

1. For terminal steps, show your `YourGitHubUsername@ubuntu` prompt, the command, and its output. For GitLab steps, show the pipeline or job and the address bar; put the terminal beside the browser when practical.
2. Use only counts, job status, and redacted metadata. Do not submit credential values, flagged lines, or raw scanner reports.
3. If an old dependency or runner blocks a task, capture the failed or queued job and explain the cause. A skipped job is not a passed check.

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

## Task 1: Build the baseline CI pipeline

### 1.1 Run only the Yarn test

In the original clone, confirm the starter and its test command before changing anything in GitLab:

```bash
cd juice-shop
git rev-parse --short HEAD
git ls-files yarn.lock
git show HEAD:package.json | grep -E '"(version|node|test)"'
```

In your private GitLab project, create `.gitlab-ci.yml` with just this first job:

```yaml
stages: [test]

yarn_test:
  stage: test
  image: node:18.20.8-bullseye
  script:
    - yarn test
```

**Commit:** `Add the Yarn test job`. **Check:** only `yarn_test` runs. The starter prints `running tests...`; this verifies the job wiring, not application test coverage. The Node image is pinned for this legacy exercise; [Node 18 is end-of-life](https://nodejs.org/en/about/previous-releases).

### 1.2 Install dependencies before the test

Under `yarn_test → script`, insert this block **above** `- yarn test`. Do not add another `script:` key:

```yaml
    - |
      if [ "${JUICE_SHOP_INSTALL_MODE:-dependencies}" != 'placeholder-only' ]; then
        if [ -f yarn.lock ]; then set -- --frozen-lockfile; else set --; fi
        yarn install "$@" --ignore-scripts --ignore-optional --non-interactive
      else
        echo 'Dependency install skipped; this is a CI wiring check only.'
      fi
```

**Commit:** `Install Yarn dependencies before the test`. **Check:** the download step runs before `yarn test`. Skipping lifecycle scripts keeps this job from building the old Angular frontend. If old packages will not resolve, record the first useful error, then set `JUICE_SHOP_INSTALL_MODE=placeholder-only` in **Settings → CI/CD → Variables** and run a new pipeline. Remove the variable to retry the install. Task 2's writer will be skipped in this fallback mode.

### 1.3 Prepare the legacy Dockerfile

For the recorded **source build**, edit `Dockerfile` in GitLab. Do not change the application code.

1. Make the first five lines read as below. Keep the following `RUN npm install` line and the rest of the installer stage:

   ```dockerfile
   FROM node:18.20.8-bullseye AS installer
   COPY . /juice-shop
   WORKDIR /juice-shop
   ENV CYPRESS_INSTALL_BINARY=0
   RUN npm i -g typescript@4.6.4 ts-node@10.9.2
   ```

2. Replace only the second `FROM` line so both stages use the same Debian family:

   ```dockerfile
   FROM node:18.20.8-bullseye-slim
   ```

3. Replace the last line so the runtime starts the JavaScript entry point with Node:

   ```dockerfile
   CMD ["node", "/juice-shop/build/app.js"]
   ```

**Commit:** `Pin the legacy Dockerfile runtime and tools`. This compatibility change does not guarantee that all unpinned dependencies will still resolve. For a supported runtime, use a [maintained upstream Juice Shop release](https://github.com/juice-shop/juice-shop/releases/tag/v20.5.0) with its matching Node version, dependencies, and Dockerfile together. Keep any Juice Shop version isolated.

### 1.4 Add a build job without publishing

In `.gitlab-ci.yml`, change `stages: [test]` to `stages: [test, build]`. Append this job flush left after `yarn_test:` and its contents:

```yaml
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
  dependencies: []
  script:
    - docker info
    - |
      case "${JUICE_SHOP_BUILD_MODE:-source}" in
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

**Commit:** `Build and tag the Juice Shop image`. **Check:** `build_image` follows `yarn_test`. Look for a `juice-shop-source` tag and image ID. Nothing is pushed to a registry. If `docker info` fails, check the service alias and ask the runner owner to check TLS and the `/certs/client` volume. The build job does not download artifacts from previous jobs (`dependencies: []`).

### 1.5 Use the reference image only if the source build fails

After capturing the source-build error, create `Dockerfile.reference` at the root of your private GitLab repository:

```dockerfile
FROM bkimminich/juice-shop:v14.5.1
```

**Commit:** `Add the legacy reference fallback`. Set `JUICE_SHOP_BUILD_MODE=reference` in project variables and start a **new** default-branch pipeline. **Check:** the job logs show `juice-shop-reference` and an image ID. The [prebuilt image](https://hub.docker.com/r/bkimminich/juice-shop/tags?page=2) keeps the lab moving; it does not contain your source changes. The scanners still read your project's own files. Remove this variable to return to source mode.

**Screenshot Required:** `task1_clone_and_version.png`, `task1_baseline_pipeline.png`.

## Task 2: Cache Yarn downloads

### 2.1 Add the cache writer

Replace the existing `stages` line with `stages: [cache, test, build]`. Between `stages` and `yarn_test`, insert this job flush left:

```yaml
create_cache:
  stage: cache
  image: node:18.20.8-bullseye
  rules:
    - if: '$JUICE_SHOP_INSTALL_MODE == "placeholder-only"'
      when: never
    - when: on_success
  cache:
    key:
      files: [package.json, yarn.lock]
    paths: [.yarn-cache/]
    policy: pull-push
  script:
    - |
      if [ -f yarn.lock ]; then set -- --frozen-lockfile; else set --; fi
      yarn install "$@" --ignore-scripts --ignore-optional --non-interactive --cache-folder .yarn-cache
```

**Commit:** `Add the Yarn cache writer`. **Check:** `create_cache` runs first and logs that it saved the cache. `yarn_test` does not restore it yet. In the recording the cache included `node_modules/`, `yarn.lock`, and `.yarn`; here it holds downloads only. GitLab ignores missing inputs to `cache:key:files` when at least one listed file exists, so `package.json` gives the starter a key even without a tracked lockfile.

### 2.2 Restore the cache in the existing test job

Inside `yarn_test`, add these lines at the same indentation as `stage` and `image`, above `script:`:

```yaml
  cache:
    key:
      files: [package.json, yarn.lock]
    paths: [.yarn-cache/]
    policy: pull
```

In that same job, add `--cache-folder .yarn-cache` to the install command inside the `if`. The updated line is:

```bash
yarn install "$@" --ignore-scripts --ignore-optional --non-interactive --cache-folder .yarn-cache
```

Leave `- yarn test` where it is. **Commit:** `Restore the Yarn cache in the test job`. **Check:** the writer still saves the cache and the test job checks/restores the same key. A cache miss may mean the two runners do not share a cache. Compare logs rather than assuming a speedup. If you needed `placeholder-only`, document the skipped cache instead of claiming a hit.

**Screenshot Required:** `task2_cache_save_restore.png`.

## Task 3: Scan locally with Gitleaks

Use the original clone on Ubuntu. It contains the course history, unlike the private copy. The `dir` and `git` commands replace the recording's older `detect` command.

### 3.1 Scan the current files

From inside the original `juice-shop` directory:

```bash
export GITLEAKS_IMAGE=ghcr.io/gitleaks/gitleaks:v8.24.2
docker pull "$GITLEAKS_IMAGE"
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
  "$GITLEAKS_IMAGE" dir --redact=100 /repo
printf 'Working-tree exit: %s\n' "$?"
```

**Check:** record the count and exit status. Do not print matched values.

### 3.2 Scan Git history

Use the same command with `git` in place of `dir`:

```bash
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
  "$GITLEAKS_IMAGE" git --redact=100 /repo
printf 'History scan exit: %s\n' "$?"
```

**Check:** compare the two scopes and counts. Counts depend on the history and scanner version. A deleted value can remain in a past commit. If a value was exposed, revoke or rotate it before coordinating cleanup with the owner.

**Screenshot Required:** `task3_local_secret_scan.png`, `task3_history_scan.png`.

## Task 4: Add Gitleaks in CI and before a commit

### 4.1 Add one blocking CI job

Insert this job flush left immediately above `build_image:`. The runner scans the history available in your **private** project.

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
    - gitleaks git --redact=100 .
```

**Commit:** `Add a blocking Gitleaks job`. **Check:** a finding makes the job fail and prevents `build_image` from running. Verify the finding count; a missing image or runner error is not a finding. If your cleaned copy returns zero, note that it passed and use the inert marker in the next step to see a rejection.

### 4.2 Create a local test rule and hook

On Ubuntu, from inside your original clone, create a disposable local copy:

```bash
hook_dir=$(mktemp -d)
git clone --no-hardlinks --no-tags --single-branch . "$hook_dir/juice-hook"
cd "$hook_dir/juice-hook"
git remote remove origin
git config --local user.name 'DevSecOps Lab'
git config --local user.email 'student@example.invalid'
git config --local core.hooksPath .git/hooks
```

Create `.gitleaks.toml` in this scratch copy. The extra rule recognizes only the invented marker; it keeps the normal rule set enabled.

```toml
[extend]
useDefault = true

[[rules]]
id = 'devsecops-lab-marker'
description = 'Synthetic classroom marker; no service accepts it'
regex = '''DEMO_ONLY_[A-Z0-9]{12}'''
keywords = ['DEMO_ONLY_']
```

Create `.git/hooks/pre-commit` (no `.sample` extension):

```sh
#!/bin/sh
set -eu

root=$(git rev-parse --show-toplevel)
exec docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$root,target=/repo,readonly" -w /repo \
  ghcr.io/gitleaks/gitleaks:v8.24.2 git --pre-commit --staged --redact=100 /repo
```

```bash
chmod +x .git/hooks/pre-commit
```

### 4.3 Test the rejection, then make one clean commit

Stage the harmless marker and try to commit:

```bash
printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > lab-marker.txt
git add -- .gitleaks.toml lab-marker.txt
git rev-parse --short HEAD
git commit -m 'Test rejection of a lab marker'
git rev-parse --short HEAD
```

**Check:** one finding is reported and `HEAD` is unchanged. Now replace the marker and stage the file again:

```bash
printf '%s\n' 'No credentials in this file.' > lab-marker.txt
git add -- lab-marker.txt
git commit -m 'Commit the clean lab fixture'
git log -1 --oneline
```

**Check:** the clean commit appears. The hook checks staged changes, not all history. Hooks such as `pre-commit` and `pre-push` run in your local checkout; server-side hooks such as `pre-receive` run where the push is received. Keep the CI job to give the team a shared check. Do not publish this scratch copy.

**Screenshot Required:** `task4_gitleaks_ci.png`, `task4_hook_blocks.png`, `task4_hook_allows.png`.

## Task 5: Triage findings and protect CI variables

### 5.1 Change one policy line

Back in GitLab, in the existing `gitleaks` job, change `allow_failure: false` to:

```yaml
  allow_failure: true
```

**Commit:** `Make Gitleaks advisory for this training baseline`. **Check:** a finding still gives a warning/nonzero exit, but the build can run. Advisory does not mean safe or clean. Record one private finding's rule ID and why it needs review, without copying the matched value.

### 5.2 Review one synthetic exception locally

Create two identical, inert files in a fresh scratch directory:

```bash
triage_dir=$(mktemp -d)
cd "$triage_dir"
printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > known-fixture.txt
cp known-fixture.txt positive-control.txt
```

Use the **same** `.gitleaks.toml` content from Task 4.2 in this scratch directory. Run the first scan:

```bash
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
  ghcr.io/gitleaks/gitleaks:v8.24.2 dir --redact=100 /repo
```

**Check:** two matches. Append this block to that scratch configuration and rerun the same scan:

```toml
[[rules.allowlists]]
description = 'Reviewed inert fixture, this lab-only rule only'
paths = ['''(?:^|/)known-fixture\.txt$''']
```

**Check:** only `positive-control.txt` still triggers the rule. If both disappear, the exception is too broad. Do not add this exception to the real CI job or exclude all test files. For a real exposure, revoke or rotate the credential; for a missed finding, review the rules and scope instead of treating a clean log as proof.

### 5.3 Move the registry values outside YAML

In GitLab, open **Settings → CI/CD → Variables**. The publish extension reads three names: `DOCKER_USER` (Docker Hub username), `DOCKER_PASS` (scoped write token), and `IMAGE_NAME` (your private `namespace/repository`). Show only the names for the screenshot. Leave `IMAGE_NAME` unset unless you intend to publish to an approved private registry. If you do publish, use a **protected**, **masked and hidden** token where supported, and restrict who can edit the pipeline. Do not add an inline credential even temporarily.

### 5.4 Add the optional private registry push

In `build_image`, append the following block to its existing `script:` list after the build/inspect block. Do not add a separate `script:` key. The existing build job still works without a token.

```yaml
    - |
      if [ "${JUICE_SHOP_BUILD_MODE:-source}" = source ] &&
         [ "${CI_COMMIT_BRANCH:-}" = "$CI_DEFAULT_BRANCH" ] &&
         [ "${CI_COMMIT_REF_PROTECTED:-false}" = true ] &&
         [ -n "${IMAGE_NAME:-}" ]; then
        : "${DOCKER_USER:?Set DOCKER_USER in GitLab variables}"
        : "${DOCKER_PASS:?Set DOCKER_PASS in GitLab variables}"
        export DOCKER_CONFIG="$(mktemp -d)"
        trap 'docker logout >/dev/null 2>&1 || true' EXIT
        printf '%s' "$DOCKER_PASS" | docker login --username "$DOCKER_USER" --password-stdin
        docker tag "$local_image" "$IMAGE_NAME:$CI_COMMIT_SHORT_SHA"
        docker push "$IMAGE_NAME:$CI_COMMIT_SHORT_SHA"
      else
        echo 'Registry push skipped: requires a source image, protected default branch, and IMAGE_NAME.'
      fi
```

**Commit:** `Use protected variables for the optional registry push`. **Check:** a normal lab run with no `IMAGE_NAME` logs `Registry push skipped`. A reference image is never pushed. If you chose to publish from a protected default branch in source mode, verify the commit tag privately. Keep registry access narrow and never publish a deliberately insecure training app to a public repository.

**Screenshot Required:** `task5_triage.png`, `task5_ci_variable_metadata.png`.

## Task 6: Add njsscan and Semgrep

### 6.1 Run njsscan with its default warning policy

Insert this job above `build_image`. It checks source files, so no application needs to be running. The job prints rule IDs and severities without printing the matched code; the full report stays restricted to project maintainers.

```yaml
njsscan:
  stage: test
  allow_failure: true
  image: python:3.12-slim
  before_script:
    - python -m pip install --no-cache-dir 'njsscan==1.0.2'
  script:
    - |
      status=0
      njsscan --json -o njsscan-report.json . || status=$?
      python - <<'PY'
      import json
      with open('njsscan-report.json', encoding='utf-8') as report:
          data = json.load(report)
      for group in ('nodejs', 'templates'):
          for rule, finding in sorted(data.get(group, {}).items()):
              print(rule, finding['metadata']['severity'])
      print('Scanner errors:', len(data.get('errors', [])))
      PY
      printf 'njsscan exit: %s\n' "$status"
      exit "$status"
  artifacts:
    access: maintainer
    when: always
    expire_in: 1 day
    paths: [njsscan-report.json]
```

**Commit:** `Add njsscan with default warning behavior`. **Check:** on the reference snapshot look for `node_md5 WARNING` and `njsscan exit: 0` if there are no errors. A green job can still have a finding. If it fails to install or does not produce a report, resolve that first.

### 6.2 Make one change to the njsscan command

Inside the existing `- |` block, replace only the line starting with `njsscan --json` with the following. Keep its existing indentation:

```bash
njsscan --exit-warning --json -o njsscan-report.json . || status=$?
```

**Commit:** `Make njsscan warnings return a nonzero exit`. **Check:** the same warning now produces `njsscan exit: 1`. `allow_failure: true` makes the GitLab job advisory. The recording combined this edit with adding Semgrep; make it a separate commit here so you can see which change affected the result.

### 6.3 Run Semgrep alongside njsscan

Insert the new job below `njsscan` and above `build_image`. Do not add another stage:

```yaml
semgrep:
  stage: test
  allow_failure: true
  image:
    name: semgrep/semgrep:1.172.0
    entrypoint: ['']
  script:
    - |
      status=0
      semgrep scan --disable-version-check --metrics=off --config p/javascript --error \
        --json --output semgrep-report.json . || status=$?
      python3 - <<'PY'
      import json
      with open('semgrep-report.json', encoding='utf-8') as report:
          data = json.load(report)
      print('Findings:', len(data.get('results', [])))
      print('Scanned files:', len(data.get('paths', {}).get('scanned', [])))
      print('Reported scanner errors:', len(data.get('errors', [])))
      PY
      printf 'Semgrep exit: %s\n' "$status"
      exit "$status"
  artifacts:
    access: maintainer
    when: always
    expire_in: 1 day
    paths: [semgrep-report.json]
```

**Commit:** `Add the Semgrep JavaScript job`. **Check:** read the findings count and scanned-file count before looking at the job status. `--error` returns a nonzero exit on findings; a rules download or parse error is not proof that the source is clean. The Community Edition command uses the recording's `p/javascript` ruleset without requiring a Semgrep account. The runner needs access to the public rule registry.

Your final pipeline shows these stages:

| Stage | Jobs |
| --- | --- |
| `cache` | `create_cache` (skipped in placeholder-only mode) |
| `test` | `yarn_test`, `gitleaks`, `njsscan`, `semgrep` |
| `build` | `build_image` |

The test jobs can run in parallel if the runner has capacity. Compare one Semgrep rule ID with the njsscan warning and explain why the scanners need not report the same results. Use the job summary for your evidence, not the raw artifacts.

### 6.4 Optional: verify a fix on a harmless file

In a fresh local scratch directory, create `lab-rule.yml`:

```yaml
rules:
  - id: lab-weak-md5
    languages: [javascript]
    severity: WARNING
    message: Use a modern hash for the classroom build-label digest.
    pattern: $CRYPTO.createHash('md5')
```

Create `lab-digest.js`. This hashes a public label, not a password:

```javascript
const crypto = require('node:crypto');
crypto.createHash('md5').update('public-build-label').digest('hex');
```

Run the local rule in that directory:

```bash
docker pull semgrep/semgrep:1.172.0
docker run --rm --network none --entrypoint semgrep \
  --mount "type=bind,source=$PWD,target=/src,readonly" -w /src \
  semgrep/semgrep:1.172.0 scan --disable-version-check --metrics=off \
  --config lab-rule.yml --error --no-git-ignore lab-digest.js
printf 'Semgrep exit: %s\n' "$?"
```

**Check:** it exits `1`. Change only `md5` to `sha256` in the JavaScript file and rerun. It should exit `0`. This tests the local rule, not the safety of the whole app. Do not commit these exercise files to GitLab.

**Screenshot Required:** `task6_njsscan_warning_policy.png`, `task6_semgrep_summary.png`, `task6_final_pipeline.png`.

## Final Submission Checklist

- [ ] Save `Lab1_Solution.pdf`, `gitlab-ci.final.yml`, and your `screenshots/` in your coursework repository's `Labs/Lab01/` folder.
- [ ] Include all 13 screenshots or document blockers. State whether you used the source or reference image and whether the cache was restored or skipped.
- [ ] Explain one Gitleaks finding, the two njsscan exits, and a Semgrep coverage gap. Never submit credentials, full scanner reports, or the application clone.

## Official References

- [Course Juice Shop repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) · [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- GitLab: [Pipeline Editor](https://docs.gitlab.com/ci/pipeline_editor/), [YAML syntax](https://docs.gitlab.com/ci/yaml/), [caching](https://docs.gitlab.com/ci/caching/), [Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/), and [CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [Git hooks](https://git-scm.com/docs/githooks), [Gitleaks](https://github.com/gitleaks/gitleaks), [njsscan](https://github.com/ajinabraham/njsscan), and [Semgrep CLI](https://semgrep.dev/docs/cli-reference)
- [Docker login](https://docs.docker.com/reference/cli/docker/login/) and [Node.js release status](https://nodejs.org/en/about/previous-releases)
