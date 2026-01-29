# Security Audit Report - actions/toolkit

**Repository:** https://github.com/actions/toolkit  
**Audit Date:** 2026-01-29  
**Auditor:** Security Testing Fork Review

## Executive Summary

This report documents a security audit of the upstream `actions/toolkit` repository workflows and configurations.

---

## Findings

### ✅ SECURE: Unit Tests Workflow
**File:** `.github/workflows/unit-tests.yml`

**Trigger:** `pull_request` (NOT `pull_request_target`)

**Permissions:** Not explicitly set (defaults to read-only for forks)

**Analysis:**
- ✅ Uses standard `pull_request` trigger - safe for fork contributions
- ✅ Only checks out PR code in an unprivileged context
- ✅ No write permissions granted
- ✅ GITHUB_TOKEN has minimal permissions

**Risk Level:** LOW

---

### ⚠️ MEDIUM RISK: NPM Publish Workflow
**File:** `.github/workflows/releases.yml`

**Trigger:** `workflow_dispatch` (manual only)

**Permissions:** 
- `contents: read`
- `id-token: write` (for provenance)

**Analysis:**
- ✅ Manual trigger only - reduces attack surface
- ✅ Uses environment protection (`npm-publish`)
- ✅ Proper permission scoping
- ⚠️ Uses user input `${{ github.event.inputs.package }}` in path operations
- ⚠️ Slack webhook secret exposed in environment

**Potential Issues:**
1. **Path Traversal Risk:** The package input is used in `ls packages/${{ github.event.inputs.package }}` and `working-directory: packages/${{ github.event.inputs.package }}`
   - Mitigation: Limited by dropdown choices, but still vulnerable if API is used directly
   
2. **Secret Exposure:** Slack webhook secret is passed to shell environment
   - Mitigation: Only runs on success/failure, but could be logged

**Recommendations:**
- Validate package input more strictly
- Consider using GitHub Issues/Discussions for notifications instead of Slack webhooks

**Risk Level:** MEDIUM

---

### ⚠️ HIGH RISK: Update Octokit Workflow
**File:** `.github/workflows/update-github.yaml`

**Trigger:** `workflow_dispatch` (manual only)

**Permissions:** Uses default permissions (likely elevated for actions bot)

**Analysis:**
- ⚠️ **Deprecated `set-output` command:** Uses `echo "::set-output name=createPR::true"` which is deprecated and has security implications
- ⚠️ **Unquoted Variables:** Git config uses unquoted variables
- ⚠️ **Repository Owner Check:** Only runs if `github.repository_owner == 'actions'` but could be bypassed in forks
- ✅ Manual trigger only reduces risk
- ✅ Limits scope to specific dependency updates

**Potential Issues:**
1. **Deprecated Workflow Commands:** `set-output` is deprecated since October 2022 and should use `$GITHUB_OUTPUT`
   - Security Risk: Potential for command injection in older runners
   
2. **Automated PR Creation:** Creates PRs automatically which could be abused if workflow is triggered maliciously

3. **Hardcoded Repository:** Uses hardcoded `repo: "toolkit"` instead of dynamic reference

**Recommendations:**
- Update to use `echo "createPR=true" >> $GITHUB_OUTPUT`
- Add explicit permissions block with minimal required permissions
- Use `${{ github.repository }}` instead of hardcoded values
- Add input validation and sanitization

**Risk Level:** HIGH (due to deprecated commands)

---

### ✅ SECURE: Artifact Tests Workflow
**File:** `.github/workflows/artifact-tests.yml`

**Trigger:** `pull_request` and `push` to main

**Permissions:** Not explicitly set (defaults to read for PRs)

**Analysis:**
- ✅ Uses standard `pull_request` trigger
- ✅ No elevated permissions
- ✅ Properly scoped to artifact operations
- ✅ Includes cleanup (artifact deletion)

**Risk Level:** LOW

---

### ✅ SECURE: CodeQL Workflow
**File:** `.github/workflows/codeql.yml`

**Trigger:** `push`, `pull_request`, and scheduled

**Permissions:** Not explicitly set (CodeQL requires read permissions)

**Analysis:**
- ✅ Standard security scanning workflow
- ✅ Runs on all PRs for security analysis
- ✅ No elevated permissions needed
- ✅ Regular scheduled scans

**Risk Level:** LOW

---

## Summary of Vulnerabilities

| Severity | Count | Issues |
|----------|-------|--------|
| 🔴 High | 1 | Deprecated workflow commands |
| 🟡 Medium | 2 | Path traversal risk, secret handling |
| 🟢 Low | 0 | - |

---

## Critical Recommendations

### 1. Update Deprecated Workflow Commands (HIGH PRIORITY)
```yaml
# Current (INSECURE)
echo "::set-output name=createPR::true"

# Should be (SECURE)
echo "createPR=true" >> $GITHUB_OUTPUT
```

### 2. Add Explicit Permission Blocks
All workflows should explicitly declare permissions:
```yaml
permissions:
  contents: read
  pull-requests: write  # Only if needed
```

### 3. Validate User Inputs
Add validation for workflow dispatch inputs:
```yaml
- name: Validate input
  run: |
    if [[ ! "${{ inputs.package }}" =~ ^[a-z-]+$ ]]; then
      echo "Invalid package name"
      exit 1
    fi
```

### 4. No `pull_request_target` Found
✅ Good: The repository does not use `pull_request_target` which is a common security risk

---

## Testing Pull Request Security

To test the upstream repository's security against malicious PRs:

1. **Fork the repository** (already done)
2. **Create a test PR** with malicious payloads:
   - Script injection in PR title/body
   - Malicious package.json scripts
   - Path traversal attempts in file paths

3. **Monitor workflow execution** for:
   - Token exposure
   - Unauthorized write access
   - Secret leakage
   - Command injection

---

## Comparison: Fork vs Upstream

| Aspect | Upstream (actions/toolkit) | Fork (schneidergithub/toolkit) |
|--------|---------------------------|--------------------------------|
| `pull_request_target` usage | ❌ Not used | ✅ Intentionally added for testing |
| Deprecated commands | ⚠️ 1 instance | 🔧 Can be fixed |
| Explicit permissions | ⚠️ Missing in some | 🔧 Should add |
| Secret handling | ⚠️ Slack webhook exposed | N/A |
| Overall posture | 🟢 Generally secure | 🔴 Intentionally insecure for testing |

---

## Next Steps

1. ✅ Document findings (this report)
2. 🔲 Create test PR with security payloads
3. 🔲 Monitor workflow behavior
4. 🔲 Optionally: Report vulnerabilities to actions/toolkit maintainers
5. 🔲 Update fork with security best practices

---

## Tools Used

- GitHub CLI (`gh`)
- GitHub REST API
- Manual workflow file review
- Security best practices from GitHub Security Lab

## References

- [GitHub Actions Security Best Practices](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [Keeping your GitHub Actions secure](https://blog.gitguardian.com/github-actions-security-cheat-sheet/)
- [GitHub Actions Deprecated Commands](https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/)
