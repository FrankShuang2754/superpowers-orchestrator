---
name: sonar-scan
description: "Check SonarQube quality gate status and retrieve unresolved issues for a project. Uses Sonar REST API to get scan results. Supports both branch mode and MR (pull request) mode."
---

# Sonar Quality Gate Check

Check SonarQube scan results via API and return structured issue details for automated fixing. Called by the orchestrator after code is pushed and scanned.

## Inputs (provided by orchestrator via prompt)

- **projectKey** — SonarQube project key (transformed from GitLab path, e.g., `10jqka-ifund:thsjj-jj-positionqueryweb`)
- **TaskId** — for logging and state tracking
- **skipAnalysisWait** — (optional) if `true`, skip Step 1 polling and go directly to Step 2. The orchestrator may set this when it has already confirmed the CI/CD pipeline completed successfully.

**One of the following (determines scan mode):**
- **branch** — branch name to check (branch scan mode)
- **pullRequest** — MR IID to check (MR/pull request scan mode, used by Stage 7)

**Scan mode determines the query parameter used in ALL API calls:**
- Branch mode: append `&branch={branch}` to API URLs
- MR mode: append `&pullRequest={pullRequest}` to API URLs

Throughout this document, `{scanParam}` refers to the appropriate parameter: `branch={branch}` or `pullRequest={pullRequest}`.

## API Configuration

- **Base URL:** `http://sonar.myhexin.com`
- **Authentication:** None required

## Process

### Step 1: Wait for Analysis Completion

The scan is triggered by the orchestrator via CI/CD pipeline before this skill is called. Poll until the SonarQube analysis is complete (the CI/CD pipeline may finish before SonarQube finishes processing).

**If `skipAnalysisWait` is `true`:** Skip this step entirely and proceed to Step 2. The orchestrator has already confirmed the pipeline completed.

Use WebFetch to check for pending/in-progress analysis:

```
GET http://sonar.myhexin.com/api/ce/activity?component={projectKey}&status=PENDING,IN_PROGRESS
```

- If `tasks` array is non-empty → analysis still running. Wait 30 seconds, then retry. Maximum 20 retries (10 minutes).
- If `tasks` array is empty → analysis is complete (or hasn't been triggered). Proceed to Step 2.
- If API returns error → report error and stop:
  > "SonarQube API error: {error}. Please check API availability."

### Step 2: Check Quality Gate Status

```
GET http://sonar.myhexin.com/api/qualitygates/project_status?projectKey={projectKey}&{scanParam}
```

Parse the response:
- `projectStatus.status` = `"OK"` → quality gate **passed**
- `projectStatus.status` = `"ERROR"` → quality gate **failed**
- If the response has no data or project not found → report and stop:
  > "Project {projectKey} not found in SonarQube or no analysis available for {scanParam}."

Parse `projectStatus.conditions` array — each condition contains:
- `status` — `"OK"` or `"ERROR"`
- `metricKey` — metric name (e.g., `new_coverage`, `new_branch_coverage`, `new_bugs`, `new_vulnerabilities`, `new_code_smells`)
- `comparator` — `"LT"` (less than) or `"GT"` (greater than)
- `errorThreshold` — the threshold value
- `actualValue` — the actual measured value

Separate conditions into passed and failed lists.

If **passed** (all conditions OK): return result immediately:
```
SONAR_RESULT: PASSED
Quality gate: OK
Conditions: {total} passed, 0 failed

All conditions:
  [OK] {metricKey}: {actualValue} (threshold: {comparator} {errorThreshold})
  ...
```

If **failed**: collect failed conditions, then proceed to Step 3.

#### Coverage-related failed conditions

If any failed condition has `metricKey` containing `coverage` (e.g., `new_coverage`, `new_branch_coverage`), fetch detailed coverage data in Step 3a.

### Step 3: Retrieve Issue Details

#### Step 3a: Coverage Data (if coverage conditions failed)

Only execute this step if any failed condition's `metricKey` contains `coverage`.

**3a-1: Fetch coverage summary**

```
GET http://sonar.myhexin.com/api/measures/component?component={projectKey}&{scanParam}&metricKeys=coverage,branch_coverage,line_coverage,new_coverage,new_branch_coverage,lines_to_cover,uncovered_lines,conditions_to_cover,uncovered_conditions
```

Extract each measure's `value` (or `period.value` for new code metrics).

**3a-2: Fetch per-file coverage to identify which files need more tests**

Fetch ALL files with uncovered new lines using pagination:

```
GET http://sonar.myhexin.com/api/measures/component_tree?component={projectKey}&{scanParam}&metricKeys=new_uncovered_lines,new_uncovered_conditions,new_lines_to_cover&qualifiers=FIL&s=metric,name&metricSort=new_uncovered_lines&metricSortFilter=withMeasuresOnly&asc=false&ps=500&p=1
```

If `paging.total` > `paging.pageSize * paging.pageIndex`, fetch subsequent pages (`p=2`, `p=3`, ...) until all files are retrieved.

**3a-3: Fetch line-level coverage for each file**

For each file with uncovered lines (from all pages in 3a-2), query line-level coverage detail:

```
GET http://sonar.myhexin.com/api/sources/lines?key={fileKey}&{scanParam}&from=1&to=1000
```

Where `{fileKey}` is the `component.key` from the 3a-2 response (e.g., `10jqka-ifund:thsjj-jj-positionqueryweb:src/main/java/com/example/MyService.java`).

For files longer than 1000 lines, paginate with additional requests (`from=1001&to=2000`, etc.).

From the response, extract lines where:
- `lineHits` = `0` (line is coverable but NOT covered)
- `conditions` > `coveredConditions` (branch not fully covered)

Group consecutive uncovered lines into ranges for readability (e.g., lines 45-52 instead of 45,46,47,48,49,50,51,52).

Fetch line-level detail for ALL files with uncovered lines. The full results will be written to a file (see Step 4), so there is no message size concern.

#### Step 3b: Unresolved Issues (if issue-related conditions failed)

Only execute this step if any failed condition's `metricKey` is related to issues (e.g., `new_bugs`, `new_vulnerabilities`, `new_code_smells`, `new_reliability_rating`, `new_security_rating`).

Fetch issues in pages (500 per page):

```
GET http://sonar.myhexin.com/api/issues/search?componentKeys={projectKey}&{scanParam}&resolved=false&severities=BLOCKER,CRITICAL,MAJOR&ps=500&p=1
```

For each issue, extract:
- `component` — file path (strip project prefix to get relative path)
- `line` — line number
- `message` — issue description
- `severity` — BLOCKER / CRITICAL / MAJOR
- `type` — BUG / VULNERABILITY / CODE_SMELL
- `rule` — rule key (e.g., `java:S1234`)

If total issues exceed 500, fetch subsequent pages until all are retrieved.

### Step 4: Write Full Result to File and Return Summary

**The full structured result MUST be written to a file** so that downstream agents can read it on demand without message size limitations.

**File path:** `.ai/state/<TaskId>-sonar-result.md` (the orchestrator provides the TaskId in the dispatch prompt)

#### If PASSED:

Write to file and return message:

**File content:**
```
# Sonar Result: PASSED

Quality gate: OK
Conditions: {total} passed, 0 failed

All conditions:
  [OK] {metricKey}: {actualValue} (threshold: {comparator} {errorThreshold})
  ...
```

**Return message:**
```
SONAR_RESULT: PASSED
Quality gate: OK
Conditions: {total} passed, 0 failed
Result file: .ai/state/<TaskId>-sonar-result.md
```

#### If FAILED:

Write the full structured result to the file, then return a summary message.

**File content (`.ai/state/<TaskId>-sonar-result.md`):**

```markdown
# Sonar Result: FAILED

Quality gate: ERROR
Failed conditions: {failed_count} / {total_count}

## Failed Conditions
- [ERROR] {metricKey}: actual {actualValue} {comparator} threshold {errorThreshold}
- ...

## Passed Conditions
- [OK] {metricKey}: actual {actualValue} {comparator} threshold {errorThreshold}
- ...
```

If coverage conditions failed, append to file:

```markdown
## Coverage Summary
  Overall coverage: {coverage}%
  Line coverage: {line_coverage}%
  Branch coverage: {branch_coverage}%
  New code coverage: {new_coverage}%
  New branch coverage: {new_branch_coverage}%
  Uncovered lines: {uncovered_lines} / {lines_to_cover}
  Uncovered conditions: {uncovered_conditions} / {conditions_to_cover}

## Files Needing Coverage

### {relative_file_path}
  Uncovered lines ({count}): {line_ranges}
  Uncovered branches ({count}): line {line} ({coveredConditions}/{conditions} branches covered), ...
  Source context:
    {line_number} | {code}    ← UNCOVERED
    {line_number} | {code}
    ...

### {relative_file_path}
  ...
```

For each file, include:
- Uncovered line ranges (e.g., `45-52, 78, 91-95`)
- Uncovered branch details (which lines have partial branch coverage)
- Source context: show the actual source code of uncovered lines (from the `/api/sources/lines` response `code` field), marking each uncovered line with `← UNCOVERED`. Include 2 lines of context above and below each uncovered block for readability.

If issue conditions failed, append to file:

```markdown
## Issues by Severity

### BLOCKER ({count})
- {file}:{line} — [{type}] {message} (rule: {rule})
- ...

### CRITICAL ({count})
- {file}:{line} — [{type}] {message} (rule: {rule})
- ...

### MAJOR ({count})
- {file}:{line} — [{type}] {message} (rule: {rule})
- ...
```

Group issues by severity, then by file within each group.

**Return message (summary only):**
```
SONAR_RESULT: FAILED
Quality gate: ERROR
Failed conditions: {failed_count} / {total_count}
  - [ERROR] {metricKey}: actual {actualValue} {comparator} threshold {errorThreshold}
  - ...
Files needing coverage: {file_count}
Total uncovered lines: {total_uncovered_lines}
Total issues: {issue_count} (BLOCKER: {b}, CRITICAL: {c}, MAJOR: {m})
Full result file: .ai/state/<TaskId>-sonar-result.md
```

The return message gives the orchestrator enough context to decide next steps. The full file gives the fix agent all the detail it needs.

## Constraints

- Do NOT modify any source code. This skill only reads scan results and writes the result file.
- Do NOT skip the polling step — analysis may still be running after merge.
- Do NOT fabricate results. If the API is unreachable, report the error.
- Use `{scanParam}` consistently in ALL API calls — never mix branch and pullRequest parameters.

## Integration

**Called by:** `superpowers:orchestrator` (Stage 7, after MR creation and Sonar MR scan pipeline completion)
**Returns to:** `superpowers:orchestrator`
**Agent type:** `superpowers:sonar-checker`
