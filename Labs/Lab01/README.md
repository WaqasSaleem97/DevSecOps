# Lab 1: Application Vulnerability Scanning in GitLab CI

Build the Juice Shop pipeline in your **own private GitLab project**. Add each job or setting, commit it, and check the result before making the next change. Juice Shop is intentionally vulnerable; do not deploy it or make its image public.

## Getting Started

```bash
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
```

Use your usual Git workflow to push the starter files to your private GitLab repository. Do not mirror the course's old commits, which can contain credential values. Keep the original clone for the local exercises. In GitLab, use **Build → Pipeline editor** to edit and validate `.gitlab-ci.yml`, then open **Build → Pipelines** to check the run for your commit.

## Task List

- [Task 1: Build the baseline CI pipeline](#task-1-build-the-baseline-ci-pipeline)
- [Task 2: Add Yarn caching](#task-2-add-yarn-caching)
- [Task 3: Run Gitleaks locally](#task-3-run-gitleaks-locally)
- [Task 4: Add Gitleaks to CI and Git](#task-4-add-gitleaks-to-ci-and-git)
- [Task 5: Review findings and protect registry credentials](#task-5-review-findings-and-protect-registry-credentials)
- [Task 6: Add njsscan and Semgrep](#task-6-add-njsscan-and-semgrep)
- [Screenshot Rules](#screenshot-rules)

## Task 1: Build the baseline CI pipeline

### 1.1 Add the Yarn test job

In your GitLab project, open `package.json` and find `scripts.test`. In this starter it prints `running tests...`; it is a placeholder, not a full test suite.

Create `.gitlab-ci.yml` at the repository root with the test job:

```yaml
stages:
  - test

yarn_test:
  image: node:18-bullseye
  stage: test
  script:
    - yarn install
    - yarn test
```

**Commit:** `Add the Yarn test job`. **Check:** `yarn_test` installs dependencies, then runs the test command from `package.json`.

### 1.2 Add the Docker build job

Add `- build` below `- test` in `stages:`. Then append this job after `yarn_test`:

```yaml
build_image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t juice-shop:1.0 .
```

**Commit:** `Build the Juice Shop image`. **Check:** `build_image` runs after `yarn_test`. The final `.` tells Docker to use the repository root as the build context. The job builds the image without starting the application.

### 1.3 Tag and push to a private Docker Hub repository

1. Create a **private** Docker Hub repository. At the top of `.gitlab-ci.yml`, above `stages:`, add these values. Replace `YOUR_DOCKERHUB_USER` and `YOUR_PRIVATE_REPOSITORY` with your own namespace and repository name.

   ```yaml
   variables:
     IMAGE_NAME: YOUR_DOCKERHUB_USER/YOUR_PRIVATE_REPOSITORY
     IMAGE_TAG: '1.0'
   ```

2. In GitLab, open **Settings → CI/CD → Variables**. Add `DOCKER_USER` and `DOCKER_PASS` using your Docker Hub username and a token with permission to push to the private repository. Mask and protect the token and use the protected branch. The recording demonstrated literal values first and removed them later; **do not commit any credential values**.

3. Replace only the existing `script:` block under `build_image` with the following `before_script:` and `script:` blocks. Keep `image:` and `services:` above them.

   ```yaml
     before_script:
       - echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
     script:
       - docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
       - docker push "$IMAGE_NAME:$IMAGE_TAG"
   ```

**Commit:** `Tag and push the image to the private registry`. **Check:** the `build_image` job signs in, builds, and pushes. Verify the tag on your private Docker Hub **Tags** page. A green pipeline at this point only tells you the configured jobs passed. It has not checked the source for secrets or insecure code.

**Screenshot Required:** Starter file or version and the baseline pipeline with both jobs.

## Task 2: Add Yarn caching

### 2.1 Create the cache before the test stage

Insert `- cache` above `- test` in `stages:`. Add this job above `yarn_test`:

```yaml
create_cache:
  image: node:18-bullseye
  stage: cache
  script:
    - yarn install
  cache:
    key:
      files:
        - yarn.lock
    paths:
      - node_modules/
      - yarn.lock
      - .yarn
    policy: pull-push
```

**Commit:** `Create the Yarn cache`. **Check:** the cache stage runs first and the job saves the archive after installation. The starter has no tracked `yarn.lock`; when it is missing from the checkout, GitLab uses its [default cache key](https://docs.gitlab.com/ci/yaml/#cachekeyfiles).

### 2.2 Restore the cache in `yarn_test`

Paste this under the `script:` block of `yarn_test`. Indent `cache:` at the same level as `script:`. Leave both Yarn commands unchanged.

```yaml
  cache:
    key:
      files:
        - yarn.lock
    paths:
      - node_modules/
      - yarn.lock
      - .yarn
    policy: pull
```

**Commit:** `Restore the Yarn cache in the test job`. **Check:** `create_cache` can pull and save the cache; `yarn_test` only pulls it. Look for the save message in the first log and the restore message in the second.

**Screenshot Required:** Cache save and restore messages.

## Task 3: Run Gitleaks locally

### 3.1 Pull the scanner image

On Ubuntu, enter the original clone and pull the image. This pinned build still accepts the lecture's `detect` command. Newer Gitleaks documentation uses `git` for the same history scan.

```bash
cd juice-shop
docker pull ghcr.io/gitleaks/gitleaks:v8.24.2
```

### 3.2 Run the basic scan

From inside `juice-shop`, set the checkout path once. Docker mounts it read-only at `/path`. Run the basic scan first:

```bash
export PATH_TO_HOST_FOLDER="$PWD"
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PATH_TO_HOST_FOLDER:/path:ro" \
  ghcr.io/gitleaks/gitleaks:v8.24.2 detect --source /path
```

**Check:** look for the findings count. This scans Git history, so deleting a value from the current file does not remove it from earlier commits. Your count may differ from the recording.

### 3.3 Compare the lecture's verbose output

In the same terminal, the lecture adds `--verbose` to show details for each finding, such as the rule ID, file, and line number:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PATH_TO_HOST_FOLDER:/path:ro" \
  ghcr.io/gitleaks/gitleaks:v8.24.2 detect --source /path --verbose
```

**Lecture comparison only:** this form can also print the matched secret itself. Do not run it on the course clone or any repository that may contain real credentials. Use redaction in the next step.

### 3.4 Hide matched secret values

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PATH_TO_HOST_FOLDER:/path:ro" \
  ghcr.io/gitleaks/gitleaks:v8.24.2 detect --source /path --redact=100
```

`--redact=100` tells [Gitleaks](https://github.com/gitleaks/gitleaks#usage) to mask **100% of each detected secret** in its output. It does not change what the scan detects or remove any secret from Git history. For detailed output without the matched values, use `--verbose --redact=100` together.

**Screenshot Required:** Local Gitleaks summary showing the count, not any secret values.

## Task 4: Add Gitleaks to CI and Git

### 4.1 Add the CI job

In the Pipeline Editor, insert `gitleaks` above `build_image` at the left margin. Keep it in the existing `test` stage. Clearing the image entrypoint lets the runner execute `script:`. Use the command as shown only on a lab copy verified to contain no real secrets in its files or history. Otherwise, append `--redact=100` before committing so matched values stay out of the job log.

```yaml
gitleaks:
  stage: test
  image:
    name: ghcr.io/gitleaks/gitleaks:v8.24.2
    entrypoint: ['']
  script:
    - gitleaks detect --verbose --source .
```

**Commit:** `Add the Gitleaks job`. **Check:** if Gitleaks reports a finding, its nonzero exit stops the build stage. A new private copy has a different history from the course clone, so do not expect the same count. If it passes, record the result; do not add a secret to make it fail.

### 4.2 Create the pre-commit hook

In your local course clone, check the examples in `.git/hooks`:

```bash
ls .git/hooks
```

Create `.git/hooks/pre-commit` in your editor. It runs the same scan as Task 3 before Git creates a commit:

```sh
#!/bin/sh
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$(git rev-parse --show-toplevel):/path:ro" \
  ghcr.io/gitleaks/gitleaks:v8.24.2 detect --source /path --redact=100
```

Make it executable. Like the recording, this hook scans the existing history, not just the staged diff:

```bash
chmod +x .git/hooks/pre-commit
```

### 4.3 Observe the hook during a commit

Add a blank line to the local `README.md`, stage only that file, and try to commit:

```bash
git add README.md
git commit -m "Check the pre-commit hook"
```

**Check:** the hook runs automatically. In the recording it blocked the commit because the history scan still had findings, even though the edit was harmless. Do not push this local exercise. The hook runs on your machine; the GitLab job checks changes independently of it.

**Screenshot Required:** The Gitleaks CI result and the terminal output from the hook.

## Task 5: Review findings and protect registry credentials

### 5.1 Let the pipeline continue during review

In `.gitlab-ci.yml`, replace the existing `gitleaks` job from Task 4.1 with the full block below. Do not add a second `gitleaks` job. `allow_failure` is at the same indentation as `stage`, `image`, and `script`. If you added `--redact=100` in Task 4.1, keep it on the scan command.

```yaml
gitleaks:
  stage: test
  image:
    name: ghcr.io/gitleaks/gitleaks:v8.24.2
    entrypoint: ['']
  script:
    - gitleaks detect --verbose --source .
  allow_failure: true
```

**Commit:** `Keep Gitleaks findings visible without blocking the build`. **Check:** a finding can still mark the job with a warning, but the build can continue if the other required jobs pass. This changes the pipeline's response, not the finding.

### 5.2 Review a possible false positive

The starter does not include `.gitleaks.toml`. This file is optional: Gitleaks uses its built-in rules when no custom configuration is supplied. You do not need to create the file or add exclusions for this task.

1. Open your redacted Gitleaks results. If you need more detail, rerun the local scan with `--verbose --redact=100`.
2. Pick one finding. Record its rule ID and file path, then check whether the match is verified test data, an exposed credential, or needs further review. A file being under `test/` does not by itself make the finding a false positive.
3. Record your decision and the reason without copying the matched value. If the scan found nothing, record that result; do not add a credential to test it.

### 5.3 Verify the registry credentials are outside the YAML

1. Open **Settings → CI/CD → Variables** and confirm that `DOCKER_USER` and `DOCKER_PASS` are stored there. Do not display the values.
2. Check `build_image` in the Pipeline Editor. Its login command should reference the variables by name, with no literal username or token stored in the job. You already did this in Task 1.3, so no second edit is needed.
3. If a real credential was committed previously, revoke or rotate it. Moving it into CI/CD variables does not remove the old value from Git history. A scan can miss a real credential.

**Screenshot Required:** Your redacted triage notes and the CI/CD variable names with values hidden.

## Task 6: Add njsscan and Semgrep

### 6.1 Add njsscan with its default warning behavior

Insert the following job between `gitleaks` and `build_image`. `before_script` installs the tool; `script` scans the checked-out source:

```yaml
njsscan:
  stage: test
  image: python
  before_script:
    - pip3 install --upgrade njsscan
  script:
    - njsscan .
```

**Commit:** `Add the njsscan job`. **Check:** the video shows a weak-hash warning (`node_md5`) even though the job succeeds. Read the log before assuming that a green job means no findings.

### 6.2 Return a nonzero exit for warnings

Replace only `- njsscan .` with `- njsscan --exit-warning .`. Then add `allow_failure: true` at the same indentation as `stage:`. The end of the job should read:

```yaml
  script:
    - njsscan --exit-warning .
  allow_failure: true
```

**Commit:** `Show njsscan warnings as an advisory failure`. **Check:** the same warning now returns a nonzero exit. `allow_failure` lets the pipeline continue after the job finishes.

### 6.3 Add Semgrep in the same test stage

Insert `semgrep` below `njsscan` and above `build_image`. Set the JavaScript rule pack and run `semgrep ci`, as in the lecture. The course repository later updated the image name from `returntocorp/semgrep` to `semgrep/semgrep`.

```yaml
semgrep:
  stage: test
  image: semgrep/semgrep
  variables:
    SEMGREP_RULES: p/javascript
  script:
    - semgrep ci
  allow_failure: true
```

**Commit:** `Add the Semgrep JavaScript scan`. **Check:** compare its finding count and scan coverage with njsscan. Look for skipped or partly analyzed files in the summary. The final pipeline shows `create_cache`, then the test stage (`yarn_test`, `gitleaks`, `njsscan`, and `semgrep`), then `build_image`.

**Screenshot Required:** The njsscan warning result, Semgrep summary, and final pipeline graph.

## Screenshot Rules

**Exam evaluation questions screenshots are not graded.** Save your evidence in `Labs/Lab01/screenshots/` using the names below. Include your `YourGitHubUsername@ubuntu` prompt and the result for terminal steps, and the job and address bar for GitLab steps. Do not include credential values, flagged source lines, or raw scan reports.

### Required Screenshot Filenames

```text
task1_clone_and_version.png
task1_baseline_pipeline.png
task2_cache_save_restore.png
task3_local_secret_scan.png
task4_gitleaks_ci.png
task4_hook_blocks.png
task5_triage.png
task5_ci_variable_metadata.png
task6_njsscan_warning_policy.png
task6_semgrep_summary.png
task6_final_pipeline.png
```

Submit your screenshots, the final `.gitlab-ci.yml` with variable names only, and a short explanation of the scan results in `Lab1_Solution.pdf` under `Labs/Lab01/`.

> **Compatibility note:** The course starter and example images are old. Node 18 is [end-of-life](https://nodejs.org/en/about/previous-releases). If install or build fails, keep the first error for your instructor. For a Docker connection error, check that your approved runner supports [Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/). Do not add a workaround to the recorded pipeline just to make the run green.

## References

- [Course Juice Shop repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/)
- [GitLab Pipeline Editor](https://docs.gitlab.com/ci/pipeline_editor/) and [GitLab CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [Gitleaks](https://github.com/gitleaks/gitleaks), [Git hooks](https://git-scm.com/docs/githooks), [njsscan](https://github.com/ajinabraham/njsscan), and [Semgrep CLI](https://semgrep.dev/docs/cli-reference)
