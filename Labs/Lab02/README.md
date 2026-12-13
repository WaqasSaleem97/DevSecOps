# Lab 02: Vulnerability Management and Remediation

**Estimated duration:** 3 hours  
**Execution environment:** Your private GitLab project, its GitLab runner, and an instructor-approved private DefectDojo instance  
**Previous work:** [Lab 01](../Lab01/README.md) — reuse your Juice Shop project and its test, scanner, and build jobs  
**Submission directory:** `Labs/Lab02`  
**Screenshot directory:** `Labs/Lab02/screenshots`

Make one small change at a time in **your own GitLab project**. First publish the three scan reports as job artifacts. Then import and triage them in DefectDojo, automate the imports, and verify two source fixes.

```text
Labs/
└── Lab02/
    ├── README.md
    ├── Lab02_Solution.pdf
    └── screenshots/
```

The instructor supplies this README. Create the solution PDF and screenshots yourself. The pipeline and source edits live in **your private GitLab project**, not in this submission directory.

## Lab Objective

By the end of this lab, you will be able to:

- Save Gitleaks, njsscan, and Semgrep reports as GitLab job artifacts.
- Organize and import findings in DefectDojo, distinguish duplicates from false positives, and use a CWE entry to explain a weakness.
- Send the three reports to DefectDojo from the existing GitLab pipeline.
- Replace an MD5 package checksum and parameterize the product search in a training fixture. Compare the scan results before and after.

## Prerequisites

- Your own **private** Juice Shop GitLab project with the completed Lab 01 pipeline: `create_cache`, `yarn_test`, `gitleaks`, `njsscan`, `semgrep`, and `build_image`.
- A runner that can run those jobs and reach your authorized DefectDojo instance over HTTPS. You need permission to create or use the lab product, import reports, and obtain an API key.
- If you no longer have the project, clone the [starter](https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/) and complete Lab 01 in your own private GitLab project first. Create and push to your own remote; never push to the starter repository.

```bash
git clone https://gitlab.com/twn-devsecops-bootcamp/latest/juice-shop/
cd juice-shop
```

Use only your course workspace. Do not deploy Juice Shop, publish its image, or upload its reports to a public DefectDojo instance. Leave the private registry setup from Lab 01 unchanged.

## Task List

1. [Generate security scan reports](#task-1-generate-security-scan-reports)
2. [Create the DefectDojo hierarchy and import the reports](#task-2-create-the-defectdojo-hierarchy-and-import-the-reports)
3. [Triage findings and look up a CWE](#task-3-triage-findings-and-look-up-a-cwe)
4. [Automate uploads from GitLab](#task-4-automate-uploads-from-gitlab)
5. [Remediate two findings and verify the changes](#task-5-remediate-two-findings-and-verify-the-changes)

## Screenshot Rules

Capture the result, not secrets. Do not submit raw reports, API keys, token pages, registry credentials, matched secret values, or SQL inputs. Hide personal identifiers and private URLs where needed. Label before-and-after screenshots with the relevant commit short SHA or pipeline run.

| File | Evidence |
| --- | --- |
| `01-scan-artifacts.png` | The three artifact filenames in GitLab |
| `02-manual-imports.png` | The product's Tests view or engagement showing all three report types |
| `03-finding-triage.png` | One finding's safe metadata and CWE; hide any sensitive snippet |
| `04-automated-upload.png` | The `upload_reports` log with three successful import messages |
| `05-before-after.png` | Before and after comparison for the two targeted findings |

## Getting Started

Open your private GitLab project. Verify the scanner job names are exactly as shown under Prerequisites. Use **Build > Pipeline editor** for `.gitlab-ci.yml` and the **Web IDE** for `upload-reports.py` and the source files. For each GitLab checkpoint below, validate the YAML when you change it, commit, open **Build > Pipelines**, and check the new run before moving on. If you use a work branch, make sure it is eligible to receive your protected variables before automating imports.

## Task 1: Generate security scan reports

### 1.1 Export the Gitleaks JSON report

In `.gitlab-ci.yml`, replace the existing `gitleaks` job. Do not add a second job with the same name.

<!-- snippet:gitleaks -->
```yaml
gitleaks:
  stage: test
  image:
    name: ghcr.io/gitleaks/gitleaks:v8.24.2
    entrypoint: [""]
  script:
    - >-
      gitleaks detect --verbose --source . --redact=100
      -f json -r gitleaks.json
  allow_failure: true
  artifacts:
    when: always
    paths:
      - gitleaks.json
```

`-f json` selects the format and `-r` names the file. `--redact=100` masks the detected value in the output; it neither removes it from Git history nor makes the entire report safe to publish. The folded YAML line (`>-`) runs as one command. `allow_failure: true` keeps a finding advisory; `artifacts: when: always` tries to save the file even when the job exits nonzero. It cannot save a file the scanner never writes.

**Commit:** `Publish the Gitleaks JSON report`. **Check:** `gitleaks.json` appears in the job's artifacts.

### 1.2 Export the njsscan SARIF report

Replace the existing `njsscan` job. SARIF is Static Analysis Results Interchange Format.

<!-- snippet:njsscan -->
```yaml
njsscan:
  stage: test
  image: python
  before_script:
    - pip3 install --upgrade njsscan
  script:
    - njsscan --exit-warning . --sarif -o njsscan.sarif
  allow_failure: true
  artifacts:
    when: always
    paths:
      - njsscan.sarif
```

**Commit:** `Publish the njsscan SARIF report`. **Check:** download `njsscan.sarif`. `--exit-warning` keeps warnings visible in CI while `allow_failure` lets the pipeline continue.

### 1.3 Export the Semgrep JSON report

Replace the existing `semgrep` job.

<!-- snippet:semgrep -->
```yaml
semgrep:
  stage: test
  image: semgrep/semgrep
  variables:
    SEMGREP_RULES: p/javascript
  script:
    - semgrep ci --json --output semgrep.json
  allow_failure: true
  artifacts:
    when: always
    paths:
      - semgrep.json
```

**Commit:** `Publish the Semgrep JSON report`. **Check:** `semgrep.json` is attached even when the job reports findings. Keep the same rules in the baseline and follow-up runs.

### 1.4 Download one set of reports

1. Open the **latest** pipeline for your commit. Open a scanner job and use **Browse** or **Download** under its artifacts. You can also open **Build > Artifacts** and expand the three jobs. If you download an archive, extract the report file before importing it.
2. Save the three files from the **same pipeline** outside your Git checkout. Note the commit SHA for your baseline. Do not commit these reports.
3. Open only the redacted report locally. Observe the rule ID, file path, and line. If a real credential is suspected, do not copy it; notify the owner, rotate it, and follow the team's cleanup process.

**Screenshot Required:** `01-scan-artifacts.png`.

## Task 2: Create the DefectDojo hierarchy and import the reports

### 2.1 Create the Product Type and Product

1. In DefectDojo, open **Products > Product Types** and add a Product Type named **Secure App**, or use the type assigned by your instructor.
2. Create a Product named **Juice Shop** under that type. If the instance is shared, use the product name reserved for your group. One product represents the application; separate services could be modeled as separate products under one type.
3. Keep track of the hierarchy: **Product Type → Product → Engagement → Test → Finding**. A Test is one scan or assessment record; a Finding belongs to that Test.

### 2.2 Make the first manual import

1. From your Product, open **Findings > Import Scan Results**. Select **Gitleaks Scan**, choose the redacted `gitleaks.json`, set the minimum severity to **Info**, and import it. Supply the actual scan date if prompted. Leave verification and bulk-close options off.
2. Where the direct product import is available, open the automatically created **Ad Hoc** engagement and its Gitleaks Test. If the instance requires you to pick an engagement, create an Interactive engagement named **Ad Hoc** and import there.
3. Record the number imported without treating it as a grading target. An empty report is valid if the scan actually ran and found nothing.

### 2.3 Create a named CI/CD engagement and import the reports

1. In your Product's **Engagements** area, create a **CI/CD** engagement named **Release Version 1.1.0**. Set your dates and responsible owner as required. Open it and note its numeric ID in the address bar, such as `/engagement/42` → `42`. Use your own ID.
2. Use **Import Scan Results** on that engagement and import each file separately. Select the parser by format and scanner, not just the file extension.

| From GitLab | File | Exact scan type |
| --- | --- | --- |
| Gitleaks | `gitleaks.json` | `Gitleaks Scan` |
| njsscan | `njsscan.sarif` | `SARIF` |
| Semgrep | `semgrep.json` | `Semgrep JSON Report` |

3. Review the Tests list. DefectDojo may display SARIF as a scanner-specific Test, such as **nodejsscan Scan (SARIF)**. A repeated Gitleaks report can show duplicates of findings from the Ad Hoc import, depending on the instance's deduplication settings.

**Screenshot Required:** `02-manual-imports.png`.

## Task 3: Triage findings and look up a CWE

### 3.1 Read a code finding

In the Product's **Findings** view, open the njsscan weak-hash finding if present. Record its severity, active/verified state, rule, file and line, CWE, and mitigation. The example is the MD5 checksum in `Gruntfile.js` (often line 73), shown as `NodeMd5` or `node_md5` and associated with CWE-327. Check **Similar Findings** for another scanner's report of the same code. If your rule set labels it differently, record the label you actually see.

### 3.2 Evaluate a duplicate or potential false positive

1. A duplicate links repeated reports of the same issue; it does not mean the code is fixed. Follow the duplicate link to the original.
2. A false positive needs evidence that the tool's finding does not apply in context. A path under a test directory is not enough. Record who reviewed it and why; do not mark a finding verified, mitigated, or false positive without support.
3. If a finding is genuine, assign it to the relevant developer with file/line, remediation, and a verification check. Do not include sensitive values in a ticket.

### 3.3 Look up the root cause

Open the [MITRE CWE entry for risky cryptography](https://cwe.mitre.org/data/definitions/327.html) or [the entry for SQL injection](https://cwe.mitre.org/data/definitions/89.html). Write one sentence describing the weakness and one describing the recommended fix. A CWE identifies a weakness type; [the OWASP Top 10 mapping](https://cwe.mitre.org/data/definitions/1344.html) organizes many such weaknesses under broader risk categories.

**Screenshot Required:** `03-finding-triage.png`.

## Task 4: Automate uploads from GitLab

### 4.1 Set the destination and API key

1. In your authorized DefectDojo account, open the user menu and select **API Key**. Use a dedicated, minimally privileged lab account if provided. Open **API v2 Docs** and check **POST `/api/v2/import-scan/`**. The request uses an `Authorization: Token …` header and multipart form fields.
2. In GitLab, open **Settings > CI/CD > Variables**. Add these variables at project level:

| Variable | Value |
| --- | --- |
| `DEFECTDOJO_URL` | Your assigned trusted HTTPS base URL, without `/api/v2` |
| `DEFECTDOJO_API_KEY` | The key only, without `Token`; select **Masked and hidden** if available |
| `DEFECTDOJO_ENGAGEMENT_ID` | The numeric ID of your CI/CD engagement from Task 2.3 |

3. Protect the variables if the work runs on a protected branch. Confirm your branch can read them. Do not paste the key into the repository, print it in CI, or include it in screenshots. Do not turn off TLS validation.

### 4.2 Write the one-report uploader

In the project root, create `upload-reports.py`. This first version uses the Gitleaks filename and scan type directly.

<!-- snippet:upload-one -->
```python
import os
import requests

file_name = "gitleaks.json"
scan_type = "Gitleaks Scan"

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

**Commit:** `Add the Gitleaks report uploader`. **Check:** the file is in the project root and contains variable names, not values. The job that runs it comes next. `active` and `verified` are separate: the API import does not itself confirm a finding. The automated Low threshold excludes Info; the manual Info threshold did not.

### 4.3 Run the uploader after Gitleaks

Add this new job below `semgrep` and above `build_image`. Keep it in `test`; do not add a new stage.

<!-- snippet:ci-one -->
```yaml
upload_reports:
  stage: test
  image: python
  needs:
    - job: gitleaks
      artifacts: true
  when: always
  before_script:
    - pip3 install requests
  script:
    - python3 upload-reports.py
```

**Commit:** `Upload the Gitleaks report after its job`. **Check:** GitLab waits for Gitleaks and downloads its artifact. The upload job logs HTTP 201, and another Gitleaks Test appears in your engagement. Without `needs`, two jobs in the same stage can start independently and the file may not be available. The fresh Python job container needs its own `requests` install. A successful import can still be followed by zero active findings if all matches are duplicates.

### 4.4 Pass the filename and map it to a parser

Replace the entire `upload-reports.py` file with the following version. `sys.argv[0]` is the script name; `sys.argv[1]` is the report filename. An unknown filename stops before sending anything.

<!-- snippet:upload-all -->
```python
import os
import sys
import requests

scan_types = {
    "gitleaks.json": "Gitleaks Scan",
    "njsscan.sarif": "SARIF",
    "semgrep.json": "Semgrep JSON Report",
}

if len(sys.argv) != 2 or sys.argv[1] not in scan_types:
    raise SystemExit("Pass gitleaks.json, njsscan.sarif, or semgrep.json")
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

### 4.5 Add all three inputs in the same commit

Before committing, replace the whole `upload_reports` job with this block. Commit both files together so the job always passes the argument the new script requires.

<!-- snippet:ci-all -->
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
  when: always
  before_script:
    - pip3 install requests
  script:
    - python3 upload-reports.py gitleaks.json
    - python3 upload-reports.py njsscan.sarif
    - python3 upload-reports.py semgrep.json
```

**Commit:** `Upload all three security reports`. **Check:** the job waits for all three scans and logs one HTTP 201 per file. Open the DefectDojo engagement and verify each Test. A successful import does not make a finding verified. Review original and duplicate records, not just the Active column.

**Screenshot Required:** `04-automated-upload.png`.

### 4.6 If an upload fails

| Symptom | Check |
| --- | --- |
| `FileNotFoundError` or no artifact | Open the scanner job; check file creation, exact spelling in `artifacts.paths`, and the uploader's `needs` list. |
| `KeyError` for a CI variable | Check its exact name and branch protection. Do not print its value. |
| Timeout, DNS, or TLS error | Check the approved runner can reach the HTTPS instance and trusts its certificate. |
| HTTP 400 | Check the scan type, file format, and engagement ID in the instance's API docs. |
| HTTP 401 or 403 | Check the key, account, and permission to import on that engagement. |

One failed command can stop the remaining commands in the job. Check which tests already exist before retrying: `import-scan` creates a new Test and deduplication may link repeated findings. It is not a reimport of an existing Test.

## Task 5: Remediate two findings and verify the changes

### 5.1 Replace the MD5 checksum

Locate the `checksum` task in `Gruntfile.js`. Replace that task only. Keep the existing `package` task that calls it.

<!-- snippet:sha256 -->
```javascript
  grunt.registerTask('checksum', 'Create .sha256 checksum files', function () {
    const fs = require('fs')
    const crypto = require('crypto')
    fs.readdirSync('dist/').forEach(file => {
      const buffer = fs.readFileSync('dist/' + file)
      const sha256 = crypto.createHash('sha256')
      sha256.update(buffer)
      const sha256Hash = sha256.digest('hex')
      const sha256FileName = 'dist/' + file + '.sha256'
      grunt.file.write(sha256FileName, sha256Hash)
      grunt.log.write(
        `Checksum ${sha256Hash} written to file ${sha256FileName}.`
      ).verbose.write('...').ok()
      grunt.log.writeln()
    })
  })
```

**Commit:** `Use SHA-256 package checksums`. **Check:** the weak-MD5 match for this task should no longer appear in the next scan if it was in your baseline. Confirm the task writes a hex SHA-256 digest to a `.sha256` sidecar; update any consumers expecting `.md5` before they use the new package. This is a file checksum, not password storage or a signature.

### 5.2 Separate SQL text from the search value

1. Open `data/static/codefixes/dbSchemaChallenge_3.ts`. This is the product-search **training fixture**, not the live route. Keep the surrounding request handling, localization, and response/error code. If absent or already fixed in your copy, tell your instructor and record that fact instead of reverting to insecure code.
2. In the query, use `:searchQuery` for both `LIKE` operands and move the `%` wildcards into `replacements`. Replace the query and the first `.then` line with the following. Leave the existing callback body and closing braces below it.

<!-- snippet:sql -->
```typescript
    models.sequelize.query(
      'SELECT * FROM Products ' +
      'WHERE ((name LIKE :searchQuery OR description LIKE :searchQuery) ' +
      'AND deletedAt IS NULL) ORDER BY name',
      {
        replacements: { searchQuery: '%' + criteria + '%' },
        type: models.Sequelize.QueryTypes.SELECT
      }
    )
      .then((products: any[]) => {
```

3. `QueryTypes.SELECT` returns the rows directly. Use `products`, not `[products]`; the latter would take only the first row. The dynamic search value is handled by Sequelize as data. An input length check or character filter does not replace parameterization.

**Commit:** `Parameterize the training search query`. **Check:** review the static query and replacement separately. If a local test harness exists, use ordinary search terms and confirm that zero results and multiple results keep the expected shape. Do not deploy or exercise an insecure endpoint. In this starter, `yarn test` is a placeholder; a green job alone does not validate the query.

### 5.3 Compare the baseline with your latest pipeline

1. Open your baseline run and the run after both fixes. In the new artifacts or imported Tests, compare the **same parser, rule, and file**. Check `Gruntfile.js` for the MD5 finding and `data/static/codefixes/dbSchemaChallenge_3.ts` for the matching SQL finding. If a scanner did not cover a rule or file at baseline, mark it **not observed** rather than claiming a fix from count alone.
2. Check that report generation, upload, and the required pipeline jobs completed. Scan counts can change with rules or repository history. Remaining Gitleaks or Semgrep findings do not invalidate the two scoped fixes.
3. Check the original findings in DefectDojo. Since this lab uses separate imports, older Findings can remain open. Record the new commit and evidence before updating any finding status. Close only what you verified.

**Screenshot Required:** `05-before-after.png`.

## Summary

You published reports from three scanners, organized and triaged the findings in DefectDojo, automated the upload, and verified targeted fixes. The outcome is a repeatable way to show what changed, not a claim that every remaining finding is resolved.

## Final Submission Checklist

- [ ] Three scan reports available as GitLab artifacts.
- [ ] Product, CI/CD engagement, and report Tests visible in DefectDojo.
- [ ] One finding explained with its CWE and a triage decision.
- [ ] `upload_reports` completed with all three report imports.
- [ ] Two source changes and a baseline-to-follow-up comparison documented.
- [ ] Five required screenshots and `Lab02_Solution.pdf` submitted; no secrets or raw reports included.

## Submission

Place your screenshots under `Labs/Lab02/screenshots/` and your solution in `Labs/Lab02/Lab02_Solution.pdf`. Include your private GitLab project link for the instructor, commit or pipeline IDs, triage decision, and before/after observations. Follow your instructor's repository access and submission instructions.

## Official References

- GitLab: [Job artifacts](https://docs.gitlab.com/ci/jobs/job_artifacts/), [`needs:artifacts`](https://docs.gitlab.com/ci/yaml/#needsartifacts), and [CI/CD variables](https://docs.gitlab.com/ci/variables/).
- DefectDojo: [Supported report parsers](https://docs.defectdojo.com/supported_tools/parsers/), [API v2](https://docs.defectdojo.com/en/api/api-v2-docs/), and [deduplication in Open Source](https://docs.defectdojo.com/triage_findings/finding_deduplication/os__deduplication_tuning/).
- Scanners: [Gitleaks v8.24.2](https://github.com/gitleaks/gitleaks/tree/v8.24.2), [njsscan CLI](https://github.com/ajinabraham/njsscan), and [Semgrep CLI](https://semgrep.dev/docs/cli-reference).
- Remediation: [Node.js hashing](https://nodejs.org/api/crypto.html#cryptocreatehashalgorithm-options) and [Sequelize replacements](https://sequelize.org/docs/v6/core-concepts/raw-queries/#replacements).
