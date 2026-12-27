# Lab 03: Software Composition Analysis with Retire.js

**Estimated duration:** 2 hours  
**Execution environment:** Your private Juice Shop GitLab project, its runner, and an authorized private DefectDojo instance  
**Previous work:** [Lab 02: Vulnerability Management and Remediation](../Lab02/README.md)  
**Submission directory:** `Labs/Lab03`  
**Screenshot directory:** `Labs/Lab03/screenshots`

Add a dependency scan to your existing pipeline. Save its report, import it into DefectDojo, then trace a finding to the dependency that needs to change. Make each change in your own GitLab project. The files you submit go here:

```text
Labs/
└── Lab03/
    ├── README.md
    ├── Lab03_Solution.pdf
    └── screenshots/
```

## Lab Objective

- Reuse the Yarn dependency cache in a new `retire` job and save `retire.json` as an artifact.
- Add the fourth report to the existing DefectDojo upload workflow.
- Read an advisory, distinguish direct from transitive dependencies, and explain how to verify a compatible fix.
- Explain the difference between a blocking scan, an advisory scan, and a successful report import.

## Prerequisites

- Your private Juice Shop GitLab project with Lab 02 completed. It should already have `create_cache`, `yarn_test`, `gitleaks`, `njsscan`, `semgrep`, `upload_reports`, `build_image`, and `upload-reports.py`.
- A runner with access to npm, the Retire.js advisory feed, the same GitLab cache used by the other Node jobs, and your private DefectDojo over trusted HTTPS.
- Your Lab 02 product and CI/CD engagement in DefectDojo. Keep `DEFECTDOJO_URL`, `DEFECTDOJO_API_KEY`, and `DEFECTDOJO_ENGAGEMENT_ID` in **Settings > CI/CD > Variables**. Check that your branch can use them. Do not put values in either source file.

If you no longer have the project, clone the [starter repository](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) and complete Labs 01 and 02 in your own private GitLab repository first. Set up your own remote when ready; do not push to the starter.

```bash
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
cd juice-shop
```

Use the private training environment only. Do not deploy Juice Shop, publish its image, or import its reports into a public service.

## Task List

1. [Add the Retire.js scan](#task-1-add-the-retirejs-scan)
2. [Save and inspect the JSON artifact](#task-2-save-and-inspect-the-json-artifact)
3. [Import the fourth report into DefectDojo](#task-3-import-the-fourth-report-into-defectdojo)
4. [Trace a finding and plan a fix](#task-4-trace-a-finding-and-plan-a-fix)
5. [Make the Retire.js scan advisory](#task-5-make-the-retirejs-scan-advisory)

## Screenshot Rules

Capture the required result and identify its commit or pipeline run in the solution PDF. Hide API keys, matched secrets, raw log tokens, private URLs, and personal identifiers. Do not submit raw scan files.

| Filename | Evidence |
| --- | --- |
| `01-retire-job.png` | `create_cache` and `retire` in the same pipeline, with the Retire.js job outcome |
| `02-retire-artifact.png` | The `retire.json` entry in the Retire.js job's artifacts |
| `03-defectdojo-import.png` | A **Retire.js Scan** Test inside your CI/CD engagement |
| `04-dependency-triage.png` | Safe finding metadata: component, version, relative path, and advisory ID if present |
| `05-advisory-pipeline.png` | The final pipeline and the Retire.js job status under the new policy |

## Getting Started

Open your private GitLab project and use **Build > Pipeline editor** for `.gitlab-ci.yml`. Use the **Web IDE** when you need to edit the pipeline and Python script in one commit. At each checkpoint validate the YAML, commit, then open **Build > Pipelines** to inspect the new run. Keep the existing scanner, test, and private build jobs unchanged.

## Task 1: Add the Retire.js scan

### 1.1 Identify the dependency input

1. Open the root `package.json` and find the `dependencies` object. Find `express-jwt` and write down the version or range requested by your checkout.
2. Look for `moment` and `underscore` in the same file. Not seeing a name there does not rule out a transitive or bundled copy.
3. Open `create_cache` in `.gitlab-ci.yml`. Confirm it runs `yarn install` and saves `node_modules/` under a cache key based on `yarn.lock`. The Retire.js job will restore this cache; it does not install the application dependencies itself.

### 1.2 Scan in the existing test stage

Add this job immediately below `semgrep` and above `upload_reports`. Do not create a new stage.

<!-- snippet:retire-console -->
```yaml
retire:
  stage: test
  image: node:18-bullseye
  cache:
    key:
      files:
        - yarn.lock
    paths:
      - node_modules/
      - yarn.lock
      - .yarn
    policy: pull
  before_script:
    - test -d node_modules
    - npm install -g retire@5.7.0
  script:
    - retire --path .
```

`policy: pull` restores the dependency cache without updating it. `test -d node_modules` stops the job if the cached dependency directory is missing. Keep the Node image aligned with your earlier jobs; `node:18-bullseye` is the legacy training image, not a production recommendation. Retire.js is pinned to a Node 18-compatible release; do not install the unpinned latest version on this image. `--path .` starts the file scan at the job's current project directory.

**Commit:** `Add Retire.js dependency scan`. **Check:** the scanner starts after the cache stage and runs in `test`. If it finds vulnerable files, exit code `13` can make the job red. First check that it reached the scanner. If it stopped before the scan, open the `create_cache` log, compare both cache keys and paths, and check that both jobs can restore the same cache. Retry after fixing the cache. Do not remove the directory check to make the pipeline green.

**Screenshot Required:** `01-retire-job.png`.

## Task 2: Save and inspect the JSON artifact

### 2.1 Make the job write a report

Replace the full `retire` job with:

<!-- snippet:retire-report -->
```yaml
retire:
  stage: test
  image: node:18-bullseye
  cache:
    key:
      files:
        - yarn.lock
    paths:
      - node_modules/
      - yarn.lock
      - .yarn
    policy: pull
  before_script:
    - test -d node_modules
    - npm install -g retire@5.7.0
  script:
    - retire --path . --outputformat json --outputpath retire.json
  artifacts:
    when: always
    paths:
      - retire.json
```

`--outputformat json` selects the report format; `--outputpath retire.json` sets its filename. The artifact is collected even when findings make the scanner exit nonzero, provided the file was created. It is normal to see less finding detail in the job log when output is redirected to a report.

**Commit:** `Save Retire.js results as a job artifact`. **Check:** open the `retire` job, choose **Browse** or **Download**, and find `retire.json`. Inspect it locally for a component, its detected version and file, and an advisory reference. A valid report with no matches is different from a missing report. Do not commit the JSON.

**Screenshot Required:** `02-retire-artifact.png`.

## Task 3: Import the fourth report into DefectDojo

### 3.1 Register the Retire.js parser

Use the Web IDE. In `upload-reports.py`, add the `retire.json` entry to the existing filename-to-parser mapping. Update the validation message too. The complete script below retains your Lab 02 variables and endpoint. **Do not commit yet**; update the job in Step 3.2 in the same commit.

<!-- snippet:upload-four -->
```python
import os
import sys
import requests

scan_types = {
    "gitleaks.json": "Gitleaks Scan",
    "njsscan.sarif": "SARIF",
    "semgrep.json": "Semgrep JSON Report",
    "retire.json": "Retire.js Scan",
}

if len(sys.argv) != 2 or sys.argv[1] not in scan_types:
    raise SystemExit("Pass gitleaks.json, njsscan.sarif, semgrep.json, or retire.json")
file_name = sys.argv[1]
scan_type = scan_types[file_name]

base_url = os.environ["DEFECTDOJO_URL"].rstrip("/")
url = base_url + "/api/v2/import-scan/"
headers = {"Authorization": "Token " + os.environ["DEFECTDOJO_API_KEY"]}
data = {
    "active": "true",
    "verified": "false",
    "scan_type": scan_type,
    "minimum_severity": "Low",
    "engagement": os.environ["DEFECTDOJO_ENGAGEMENT_ID"],
}

with open(file_name, "rb") as report:
    response = requests.post(
        url, headers=headers, data=data, files={"file": report},
        timeout=30, allow_redirects=False,
    )

if response.status_code != 201:
    raise SystemExit(f"{file_name}: import failed (HTTP {response.status_code})")
print(f"{file_name}: scan results imported successfully (HTTP 201)")
```

### 3.2 Download the artifact and pass it to the uploader

Replace the full `upload_reports` job in `.gitlab-ci.yml`. The new `needs` entry brings the Retire.js artifact into the upload job. The last command sends it using the parser you just mapped. Keep the three earlier inputs.

<!-- snippet:ci-four -->
```yaml
upload_reports:
  stage: test
  image: python
  needs:
    - job: gitleaks
      artifacts: true
    - job: njsscan
      artifacts: true
    - job: semgrep
      artifacts: true
    - job: retire
      artifacts: true
  when: always
  before_script:
    - pip3 install requests
  script:
    - python3 upload-reports.py gitleaks.json
    - python3 upload-reports.py njsscan.sarif
    - python3 upload-reports.py semgrep.json
    - python3 upload-reports.py retire.json
```

**Commit both files:** `Import the Retire.js report into DefectDojo`.

### 3.3 Confirm the Test in DefectDojo

1. In GitLab open `upload_reports` and look for `retire.json: scan results imported successfully (HTTP 201)`. The import result and the scanner result are different. A successful import is not proof that the code is safe.
2. Refresh your Juice Shop **CI/CD engagement**. In **Tests**, find **Retire.js Scan**. Use the scan date or the latest Test to avoid confusing it with an older import.
3. Open the Test and review the severity totals. Your totals may differ because the resolved packages and advisory feed can change. Check duplicate or inactive records when a repeated import has few active findings. Imported findings are not manually verified just because they appear in a Test.

If the upload did not run or the file is missing, first confirm there is a real `retire.json` artifact. Check the exact name, `needs`, and the job status; if a blocking scanner prevented the upload in your pipeline, apply Task 5 and repeat this check. For HTTP 400 check parser, file format, and engagement; for 401/403 check the key and permission without printing the key. If needed, use **Import Scan Results** on the same engagement with the real file and type **Retire.js Scan**; label that check as a manual import.

**Screenshot Required:** `03-defectdojo-import.png`.

## Task 4: Trace a finding and plan a fix

### 4.1 Read one finding

1. Open the Underscore finding if present. The worked example identifies **underscore.js 1.7.0** in `node_modules/fast.js/dist/bench.js`. Record component, detected version, relative file path, severity, and advisory ID. The file path is evidence of where the code was seen, not necessarily a package-manager dependency chain.
2. Open [CVE-2021-23358](https://nvd.nist.gov/vuln/detail/CVE-2021-23358) from **References** or look up the ID directly. The Underscore advisory describes a template-related code-injection issue; the patched boundaries for that advisory are `1.12.1` for the affected stable series and `1.13.0-2` for the affected prerelease series. Use the [package advisory](https://github.com/advisories/GHSA-cf4h-3jhx-xvhq) to check the complete ranges. A boundary for one CVE is not a recommendation to use that version in production.
3. Distinguish the CVE for this specific vulnerability from the `CWE-1035` label the parser may display. [MITRE lists CWE-1035 as a grouping](https://cwe.mitre.org/data/definitions/1035.html), not a specific weakness to assign to a CVE. Severity can differ between the scanner and an advisory source; note where your value came from.
4. If Underscore is not present, select another real result. If there are no results, record the actual empty scan and complete the analysis with the worked example. Do not add vulnerable code to force a match.

**Screenshot Required:** `04-dependency-triage.png`. If your report has no findings, capture the Test showing that outcome and write up the worked example separately.

### 4.2 Tell a bundled copy from a transitive package

1. Search the root `package.json` for `underscore`. In the worked case, the file path points inside `fast.js`. A copy of Underscore can be shipped inside a bundle; adding a top-level `underscore` dependency would not replace the code already in `dist/bench.js`.
2. For Moment, start with the path through `express-jwt`. The historical package chain is `Juice Shop → express-jwt@0.1.3 → jsonwebtoken@0.1.0 → moment@2.0.0`. Check what your own checkout resolves instead of assuming the same versions.
3. **Optional check:** In an installed local checkout of **your own** project, use Yarn Classic to confirm why each package exists. These commands list relationships; they do not modify the manifest:

<!-- snippet:yarn-why -->
```bash
yarn why fast.js
yarn why underscore
yarn why moment
```

4. If Yarn does not list Underscore but the scanner found the file, inspect the owner of the bundle and follow `yarn why fast.js`. Some checkouts hoist packages to different paths, so use the resolved graph and file evidence together.

### 4.3 Record the change and how you would verify it

1. For Underscore, identify the nearest direct dependency that introduces the `fast.js` bundle. Look for a release that replaces the bundled copy; if there is no compatible fix, propose replacing the bringing dependency. An override of a resolved package is not a fix for bytes already baked into a bundle.
2. For Moment, compare [CVE-2017-18214](https://github.com/advisories/GHSA-446m-mv8f-q348) (ReDoS, patched in `2.19.3`) and [CVE-2022-24785](https://github.com/moment/moment/security/advisories/GHSA-8hfj-j24r-96c4) (path traversal, patched in `2.29.2`). A change needs to address the applicable advisories, not just clear one finding. Check other advisories for the version you propose, too.
3. Record the proposed parent dependency change, the release notes you checked, and any API or behavior change that needs testing. Include unit and relevant integration checks, a review of the manifest/lockfile and resolved version, a new Retire.js scan, and comparison of the exact advisory and file path in DefectDojo.
4. If you verify a compatible change, do it on a separate branch in your private project and retain before/after evidence. Do not mass-update dependencies or claim remediation from a missing report. If you only assessed the fix, label it **proposed**.

## Task 5: Make the Retire.js scan advisory

### 5.1 Add the lab's reporting policy

Replace the full `retire` job with the following. The added setting is `allow_failure: true`; the scan command and report stay the same.

<!-- snippet:retire-advisory -->
```yaml
retire:
  stage: test
  image: node:18-bullseye
  cache:
    key:
      files:
        - yarn.lock
    paths:
      - node_modules/
      - yarn.lock
      - .yarn
    policy: pull
  before_script:
    - test -d node_modules
    - npm install -g retire@5.7.0
  script:
    - retire --path . --outputformat json --outputpath retire.json
  allow_failure: true
  artifacts:
    when: always
    paths:
      - retire.json
```

**Commit:** `Keep Retire.js findings visible without blocking the lab build`. **Check:** inspect the new pipeline. When findings trigger exit `13`, the scanner should be advisory; if there are no findings it may be green. Check that the artifact and import still exist. This setting also permits execution errors, so still check that a scan actually ran. Other failed jobs can still block the build.

### 5.2 Review the final static checks

In the solution PDF, match the checks to what they inspect:

| Check | Looks for |
| --- | --- |
| Gitleaks, including the local pre-commit check | Hard-coded or committed secrets |
| njsscan and Semgrep | Insecure patterns in application source |
| Retire.js | Recognizable JavaScript library files at known vulnerable versions |
| `yarn_test` | Expected application behavior, not vulnerability advisories |

Explain why `upload_reports` and `build_image` do not scan an image. Image scanning is outside this lab.

**Screenshot Required:** `05-advisory-pipeline.png`.

## Summary

The cache supplies dependency files, Retire.js produces the report, and DefectDojo makes its findings available for triage. A dependency is fixed only when a compatible change is verified with tests and a follow-up scan.

## Final Submission Checklist

- [ ] Five screenshots saved with the required names and any sensitive data hidden.
- [ ] Commit or pipeline IDs for the scanner, artifact, upload, and advisory checkpoints.
- [ ] A CVE, its affected/fixed ranges, and the evidence that points to the direct, transitive, or bundled dependency.
- [ ] A proposed or verified remediation clearly labeled, with a test and rescan plan.
- [ ] No credentials, raw reports, or private configuration in the submission.

## Submission

Place the evidence and short answers in `Labs/Lab03/Lab03_Solution.pdf`. Keep your screenshots in `Labs/Lab03/screenshots/` and your edits in your own private GitLab project.

## Official References

- [Retire.js CLI](https://github.com/RetireJS/retire.js/blob/master/node/README.md) and [release notes](https://github.com/RetireJS/retire.js/releases)
- [GitLab job artifacts](https://docs.gitlab.com/ci/jobs/job_artifacts/) and [CI/CD YAML reference](https://docs.gitlab.com/ci/yaml/)
- [DefectDojo Retire.js parser](https://docs.defectdojo.com/supported_tools/parsers/file/retirejs/) and [import example](https://defectdojo.com/integrations/retire.js)
- [Yarn Classic: yarn why](https://classic.yarnpkg.com/lang/en/docs/cli/why/) and [NVD: CVE-2021-23358](https://nvd.nist.gov/vuln/detail/CVE-2021-23358)
