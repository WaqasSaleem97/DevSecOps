# Lab 1: Application Vulnerability Scanning in GitLab CI

**Execution environment:** Your assigned Ubuntu server and an instructor-approved GitLab runner  
**Application project:** A private GitLab project initialized from the course Juice Shop clone  
**Submission repository:** Your `DevSecOps` coursework repository  
**Submission directory:** `Labs/Lab01`  
**Screenshot directory:** `Labs/Lab01/screenshots`

First, build a test-and-image pipeline. Then add Gitleaks to the developer workflow and GitLab CI, review false positives, move registry credentials into CI variables, and compare two static analyzers. Finally, prove the difference between a finding and a blocking policy with a disposable fixture.

This is a defensive code-scanning lab. Juice Shop is intentionally insecure. Keep it isolated; do not serve it on the public internet, scan external targets, run deployment jobs from old commits, or use actual credentials as test data.

```text
DevSecOps/
└── Labs/
    └── Lab01/
        ├── README.md
        ├── Lab1_Solution.pdf           # created by you
        ├── Compatibility.md
        ├── examples/                  # instructor scaffolding
        └── screenshots/               # your evidence using the exact names below
```

Keep the checked-out application and scanner reports out of your coursework repository. Submit the README, your solution PDF, the screenshots, and the final pipeline YAML as `gitlab-ci.final.yml` with variable **names only**.

## Lab Objective

By the end of this lab, you will be able to:

- Define ordered GitLab stages, run a Yarn job, build a container image, and read runner and cache logs.
- Scan a working tree and Git history with Gitleaks, then block a synthetic marker before commit.
- Add a secret scan to CI; distinguish a confirmed leak, a false positive, and a coverage gap.
- Apply least privilege and store a registry token outside the pipeline file.
- Compare njsscan and Semgrep output and demonstrate a blocking check without a live application target.

## Prerequisites

- A terminal, Git, Docker Engine, and permission to run Docker on your assigned Ubuntu server.
- Your GitHub username as your terminal username and `ubuntu` as your hostname, if required by your class.
- A private blank GitLab project that you own and an approved Linux Docker runner. For the image job, use a runner that supports the isolated TLS-enabled [Docker-in-Docker](https://docs.gitlab.com/ci/docker/docker_in_docker/) setup, including the shared `/certs/client` volume (or GitLab's supported hosted equivalent). Do not change a runner you do not administer.
- A private Docker Hub repository and a narrowly scoped access token only if completing the optional publish step. Local scans need no cloud account or registry write token.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Getting Started](#getting-started)
- [Task 1: Build the baseline CI pipeline](#task-1-build-the-baseline-ci-pipeline)
- [Task 2: Cache Yarn dependencies](#task-2-cache-yarn-dependencies)
- [Task 3: Scan locally with Gitleaks](#task-3-scan-locally-with-gitleaks)
- [Task 4: Add the CI job and pre-commit hook](#task-4-add-the-ci-job-and-pre-commit-hook)
- [Task 5: Triage findings and protect CI variables](#task-5-triage-findings-and-protect-ci-variables)
- [Task 6: Add njsscan and Semgrep](#task-6-add-njsscan-and-semgrep)
- [Final Submission Checklist](#final-submission-checklist)
- [Official References](#official-references)

## Screenshot Rules

**Exam evaluation screenshots are not graded.** They are for practice only and do not count toward the lab marks.

1. Show your `YourGitHubUsername@ubuntu` prompt, the required command, and its output. For a GitLab page, show the address bar and keep the terminal prompt visible beside it when practical.
2. Follow the screenshot instruction under each task. Keep unedited evidence readable and capture your own work.
3. Save the files in `Labs/Lab01/screenshots/`. Use the exact names below.
4. Use redacted scans or metadata-only views. Never capture or submit values, private keys, full JSON reports, unredacted console output, or a browser form containing a token. Close the secret-entry dialog before taking evidence.
5. If a shared runner is unavailable, include the queued job and show the reason in your PDF. Do not manufacture a passed job.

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

Clone the instructor files and set an absolute path to the lab folder. Then run the exact course clone command:

```bash
git clone https://github.com/WaqasSaleem97/DevSecOps.git devsecops-instructions
export LAB_FILES="$PWD/devsecops-instructions/Labs/Lab01"
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
cd juice-shop
git status --short --branch
git rev-parse HEAD
git ls-files yarn.lock
git show HEAD:package.json | grep -E '"(version|node|test)"'
```

The tested course revision is `86c3d408bd0bba65a573185d9ebe115638e64e2b`. If the upstream project changes and your instructor wants the same baseline, run `git switch -c appscan-lab 86c3d408bd0bba65a573185d9ebe115638e64e2b` on your clone. Use [Compatibility.md](Compatibility.md) before changing the version or Dockerfile.

Keep this original clone for the local history scan. Initialize a new repository from the exact checked-out source for **your private lab project**. Omit the course's inherited automation definitions and archived CI history so an old job cannot run or get published by accident. Replace the URL before pushing. This changes Git history for the lab copy, not the application source or your course clone.

```bash
export COURSE_CLONE="$PWD"
mkdir ../juice-shop-lab
git archive HEAD -- . ':(exclude).github/workflows' ':(exclude).gitlab' ':(exclude).zap' | tar -x -C ../juice-shop-lab
cd ../juice-shop-lab
git init -b main
git add --all
git commit -m "Start private lab from the course Juice Shop snapshot"
git remote add origin https://gitlab.com/YOUR_NAMESPACE/juice-shop-lab.git
git remote -v
```

## Task 1: Build the baseline CI pipeline

1. Confirm that `package.json` declares the older Node runtime. The lab CI pins Node `18.20.8` for compatibility only. The `test` script is the recorded placeholder, so the test job demonstrates wiring and exit status, not full test coverage.
2. At the application root, install the baseline YAML and reference Dockerfile:

   ```bash
   cp "$LAB_FILES/examples/baseline.gitlab-ci.yml" .gitlab-ci.yml
   cp "$LAB_FILES/examples/Dockerfile.reference" Dockerfile.reference
   git add -- .gitlab-ci.yml Dockerfile.reference
   git commit -m "Add baseline Juice Shop pipeline"
   git push -u origin HEAD:main
   ```

3. Open GitLab's pipeline editor, validate the YAML, and open the latest pipeline and both job logs. Observe `yarn_test` followed by `build_image`; the build uses the Docker client and a separate daemon. If it queues, inspect Runner status and tags. If it cannot reach the daemon, check the service alias, TLS settings, and runner volume.
4. The recording builds from the cloned source and pushes to Docker Hub. On a compatible runner, follow [the patch steps](Compatibility.md#reproduce-the-course-on-an-isolated-runner), then set `JUICE_SHOP_BUILD_MODE=source`. If the old dependencies cannot build, use the default `reference` mode. If Yarn cannot even resolve the old packages, set `JUICE_SHOP_INSTALL_MODE=placeholder-only` to continue with a CI wiring check. Identify either fallback accurately in your PDF. Leave Docker Hub publishing disabled for now.

**Screenshot Required:** `task1_clone_and_version.png`, `task1_baseline_pipeline.png`.

## Task 2: Cache Yarn dependencies

1. Open [the cache example](examples/cache.gitlab-ci.yml). Find the `cache`, `test`, and `build` stages. `create_cache` restores and uploads the download cache (`pull-push`). `yarn_test` restores the same cache (`pull`).
2. The recording caches `node_modules/`, `yarn.lock`, and `.yarn`. The lab caches `.yarn-cache/` instead to avoid carrying installed or native modules across dissimilar runners. The current starter has no tracked lockfile. Track an instructor-reviewed lockfile if your setup generates one successfully; the examples then use `--frozen-lockfile`. Run both jobs with the same Node image and cache key.

   ```bash
   cp "$LAB_FILES/examples/cache.gitlab-ci.yml" .gitlab-ci.yml
   git add -- .gitlab-ci.yml
   git commit -m "Cache Yarn downloads before testing"
   git push origin HEAD:main
   ```

3. Check `create_cache` for the save/upload and `yarn_test` for restoration. Retry or rerun a normal lab pipeline to compare a cold and warm run. A cache miss or a slower first run is normal. The container build uses a separate layer cache. If `placeholder-only` was necessary, show the failed install and explain why cache timing could not be measured; the skipped writer is not a cache hit.

**Screenshot Required:** `task2_cache_save_restore.png`.

## Task 3: Scan locally with Gitleaks

1. Pull the scanner. Run the initial scans in the original course clone so its actual Git history stays available. The checkout is mounted read-only. Use `--user` to read local Git files as their owner.

   ```bash
   cd "$COURSE_CLONE"
   export GITLEAKS_IMAGE=ghcr.io/gitleaks/gitleaks:v8.24.2
   docker pull "$GITLEAKS_IMAGE"
   docker run --rm --network none --user "$(id -u):$(id -g)" \
     --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
     "$GITLEAKS_IMAGE" dir --redact=100 /repo
   printf 'directory scan exit: %s\n' "$?"
   ```

2. Compare with a Git history scan. Expect existing training findings and record only rule ID, file path, and count. Values must never appear in your screenshots or PDF. The recording uses the older `detect --source` syntax. This image uses the `dir` and `git` commands.

   ```bash
   docker run --rm --network none --user "$(id -u):$(id -g)" \
     --mount "type=bind,source=$PWD,target=/repo,readonly" -w /repo \
     "$GITLEAKS_IMAGE" git --redact=100 /repo
   printf 'history scan exit: %s\n' "$?"
   cd -
   ```

3. Explain why removing a value from the current file does not remove it from earlier commits. On a real exposure, revoke or rotate it first, investigate scope and access, then coordinate any history cleanup with the repository owner. Do not rewrite the course repository.

**Screenshot Required:** `task3_local_secret_scan.png`, `task3_history_scan.png`.

## Task 4: Add the CI job and pre-commit hook

1. Add only the `gitleaks` block from [the complete CI example](examples/secure.gitlab-ci.yml) to the version that includes the cache. Remove its `allow_failure: true` line for this trial so the known baseline findings stop the build. The GitLab runner checks out the repository automatically. The empty `entrypoint` lets the runner run a shell, `GIT_DEPTH: '0'` makes fetched history available, and the default blocking outcome is a nonzero scan exit.
2. Commit to your private project and inspect the Gitleaks job and blocked build. In Task 5 you will explicitly choose observation mode for the deliberately noisy repository. Keep local synthetic fixtures out of the private remote as well.
3. Open a disposable clone of your local work for the hook exercise. The starting commit has existing history findings, so the hook checks **only what you stage** rather than scanning all history on every commit.

   ```bash
   lab_scratch=$(mktemp -d)
   git clone --no-hardlinks "$PWD" "$lab_scratch/juice-hook"
   cd "$lab_scratch/juice-hook"
   git config --local user.name 'DevSecOps Lab'
   git config --local user.email 'student@example.invalid'
   git config --local core.hooksPath .git/hooks
   cp "$LAB_FILES/examples/gitleaks.lab.toml" .gitleaks.toml
   install -m 0755 "$LAB_FILES/examples/pre-commit" .git/hooks/pre-commit
   ls -l .git/hooks/pre-commit*
   ```

4. Stage a synthetic marker that cannot authenticate anywhere. The hook must reject the commit. Check that `HEAD` did not move. The example constructs the marker from two strings so no realistic credential is needed.

   ```bash
   printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > lab-marker.txt
   git add -- .gitleaks.toml lab-marker.txt
   git rev-parse --short HEAD
   git commit -m "Exercise the lab marker check"
   git rev-parse --short HEAD
   ```

5. Replace the marker with safe text, re-stage, and commit. `git log -1 --oneline` should show that new commit. Do not push this scratch clone. Return to the main working copy for the remaining tasks.

   ```bash
   printf '%s\n' 'No credentials in this file.' > lab-marker.txt
   git add -- lab-marker.txt
   git commit -m "Commit clean classroom fixture"
   git log -1 --oneline
   cd -
   ```

6. Compare `pre-commit`, `pre-push` and `pre-rebase` with server-side `pre-receive`, `update` and `post-receive`. Hooks in `.git/hooks` are local and are not transferred by clone. Use CI, protected branches and an authorized server policy for consistent enforcement.

**Screenshot Required:** `task4_gitleaks_ci.png`, `task4_hook_blocks.png`, `task4_hook_allows.png`.

## Task 5: Triage findings and protect CI variables

1. In the GitLab Gitleaks job, set `allow_failure: true` temporarily. Keep the scan output and review it. The failed scan can appear as an orange warning while later jobs proceed. It has not turned the finding into a pass.
2. Compare a reviewed test fixture to a confirmed issue. A matching synthetic value can be a legitimate training finding with no real credential impact. A real credential, even in a test directory, is an incident. Do not broadly exclude test folders. In the PDF identify one rule/file pair and justify disposition without copying the matched string.
3. To try a scoped configuration **only in a scratch directory**, use the synthetic rule and its [fixture configuration](examples/gitleaks.fixture.toml). Its `[[rules.allowlists]]` applies to the lab-only rule and exactly `known-fixture.txt`; `[extend] useDefault = true` leaves production detectors enabled. Both files below carry the same inert marker. By scanning the fixture directory, only `positive-control.txt` should still match.

   ```bash
   triage_dir=$(mktemp -d)
   printf '%s%s\n' 'DEMO_ONLY_' 'TESTLAB12345' > "$triage_dir/known-fixture.txt"
   cp "$triage_dir/known-fixture.txt" "$triage_dir/positive-control.txt"
   cp "$LAB_FILES/examples/gitleaks.fixture.toml" "$triage_dir/lab-review.toml"
   docker run --rm --network none --user "$(id -u):$(id -g)" \
     --mount "type=bind,source=$triage_dir,target=/repo,readonly" -w /repo \
     "$GITLEAKS_IMAGE" dir --redact=100 --config /repo/lab-review.toml /repo
   ```

   Record who approved the fixture and a review date. Never suppress all of `test/` or disable the default rule set.
4. Under your project **Settings → CI/CD → Variables**, use the variable names `DOCKER_USER` and `DOCKER_PASS` shown in the recording. For graded screenshot evidence, either capture an empty form showing only the field names without values or use an inert test-only record and show the resulting row with the value hidden. To actually publish, create a new, scoped Docker Hub **access token**, store it as **Masked and hidden** where available, restrict it to protected refs, and set `IMAGE_NAME` to your private `<namespace>/<repository>`. Do not grant broad GitLab or Docker Hub access just to make a job pass.
5. Read the final image job's `printf ... | docker login --password-stdin`, `docker tag`, and `docker push` lines. A publish occurs only in `source` mode on the protected default branch and only with your own `IMAGE_NAME`. It is optional. If enabled, check the tag in Docker Hub without displaying token values. CI variables also need least privilege for cloud deployments, artifact stores and other external services.

**Screenshot Required:** `task5_triage.png`, `task5_ci_variable_metadata.png`.

## Task 6: Add njsscan and Semgrep

1. Add the `njsscan` job from [the complete CI example](examples/secure.gitlab-ci.yml). It uses a Python container, installs a pinned njsscan, and records JSON. Remove `--exit-warning` on the first run, then restore it on the second, as shown below. On the course baseline, look for `node_md5` as a warning. Check the tool's own exit and GitLab's independent `allow_failure` setting. An execution error is different from a successful scan with zero findings.

   ```bash
   njsscan --json -o njsscan-report.json .
   njsscan --exit-warning --json -o njsscan-report.json .
   ```
2. Add the `semgrep` job in the same `test` stage. The recording uses `SEMGREP_RULES: p/javascript` and `semgrep ci`. The lab supplies `semgrep scan --config p/javascript --error` for a no-account Community Edition run. A rule match makes `--error` return nonzero. Check rule IDs, severity, number of files scanned/skipped, and finding counts. Keep captures at the summary/settings level, without flagged source or values.
3. Copy the final example, validate, commit, and inspect the pipeline graph:

   ```bash
   cp "$LAB_FILES/examples/secure.gitlab-ci.yml" .gitlab-ci.yml
   git add -- .gitlab-ci.yml
   git commit -m "Add source and secret scanning to test stage"
   git push origin HEAD:main
   ```

4. Verify `yarn_test`, `gitleaks`, `njsscan`, and `semgrep` share the `test` stage; runner capacity determines whether they start simultaneously. They do not require a running app. Check that the three scanner jobs retain their reports even on findings. The full-repository scans remain advisory in this deliberately insecure baseline.
5. In your local scratch clone only, copy `examples/semgrep.lab.yml` into `lab-rule.yml`. Create a file `lab-digest.js` with the following harmless public-label example and scan just that file:

   ```js
   const crypto = require('node:crypto');
   crypto.createHash('md5').update('public-build-label').digest('hex');
   ```

   ```bash
   cp "$LAB_FILES/examples/semgrep.lab.yml" lab-rule.yml
   docker run --rm --network none \
     --mount "type=bind,source=$PWD,target=/src,readonly" -w /src \
     semgrep/semgrep:1.172.0 semgrep scan --metrics=off \
     --config lab-rule.yml --error --no-git-ignore lab-digest.js
   printf 'before fix: %s\n' "$?"
   ```

   Change `md5` to `sha256` in that file and rerun. The expected exit changes from `1` (rule match) to `0`. The input is a public label, not a password; for real password storage use an approved password hashing scheme. State how you would use a reviewed baseline and a separate strict gate for new high-confidence findings without blocking all work on this course clone.

**Screenshot Required:** `task6_njsscan_warning_policy.png`, `task6_semgrep_summary.png`, `task6_final_pipeline.png`.

## Summary

The baseline pipeline tests and packages. Gitleaks covers a different risk from SAST. A staged hook finds issues before commit; CI still checks independently. A clean result means only that the selected rules found nothing in what the tool scanned. Tune and validate the policy before enforcing it.

## Final Submission Checklist

- [ ] The private GitLab pipeline references the exact course clone and contains no committed credentials.
- [ ] The PDF explains the source-versus-reference image choice and includes the 13 screenshots or the documented runner blocker.
- [ ] The PDF identifies one triaged finding, the warning exit comparison, the policy change, and one remaining blind spot.
- [ ] `gitlab-ci.final.yml` and the evidence use variable names only. No raw scanner reports, instructor account details, or whole application clone are included.
- [ ] Screenshots and solution PDF are under `Labs/Lab01/` in the coursework repository. Nothing was deployed publicly.

## Submission

Commit and push your own `Labs/Lab01` submission. Do not push results to the instructor's repository. In your PDF, link your private pipeline only through the class's approved grading channel.

## Official References

- [Course Juice Shop repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) and [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [GitLab CI YAML](https://docs.gitlab.com/ci/yaml/), [caching](https://docs.gitlab.com/ci/caching/), and [CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [Git hooks](https://git-scm.com/docs/githooks) and [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Docker login](https://docs.docker.com/reference/cli/docker/login/), [njsscan](https://github.com/ajinabraham/njsscan), and [Semgrep CLI](https://semgrep.dev/docs/cli-reference)
