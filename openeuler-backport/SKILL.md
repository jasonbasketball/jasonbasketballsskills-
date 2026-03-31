---
name: openeuler-backport
description: Automates finding and backporting patches from upstream repositories to personal/forks and openEuler distribution. Use when: (1) Crawling upstream patches from any public GitHub repository, (2) Pushing patches to personal repository (GitCode/GitHub) with new branch, (3) Creating separate branches and MRs for each patch (one patch per MR), (4) Filtering out patches already submitted by others
---

# openEuler Backport Skill

## Overview

This skill automates the process of finding and backporting patches from upstream repositories to personal/forks and openEuler distribution. It handles the full workflow from repository identification to merge request creation.

## When to Use

Use this skill when you need to:
- Crawl patches from any upstream GitHub repository
- Push patches to personal repository (GitCode/GitHub) with new branch
- Backport patches from a newer upstream release to an older branch
- Create separate branches and MRs for each patch (one patch per MR)
- Filter out patches that have already been submitted by others

## ⚠️ CRITICAL: Interactive Setup (MUST DO FIRST)

When user requests to crawl upstream patches, you MUST ask these questions in order:

### Question 0: Git Configuration (MUST ASK FIRST)
Before any operation, ask: "请告诉我你的 git 配置信息（用户名和邮箱）？例如：user.name 和 user.email"

Wait for user response.

### Question 1: Upstream Repository
Ask: "请告诉我你要爬取补丁的上游公共仓是什么？（例如：atomgit.com/src-openeuler/sysmonitor）"

Wait for user response before proceeding.

### Question 2: Personal Repository
After knowing the upstream repo, ask: "请告诉我你要推送的个人仓是什么？（例如：gitcode.com/u010125028/sysmonitor）"

Wait for user response before proceeding.

### Question 3: Target Branch
After knowing both repos, ask: "你想基于哪个分支进行 backport？（例如：openEuler-24.03-LTS-SP3）"

Wait for user response before proceeding.

### Question 4: Push Token (ASK BEFORE PUSHING)
When about to push to personal repository, ask: "请提供你的 Personal Access Token 用于推送分支"

Wait for user response before proceeding.

### Git Configuration Setup

After getting git config from Question 0, configure git:

```bash
git config user.name "Your Name"
git config user.email "your@email.com"
```

### Push Token Handling

When pushing with token, construct the URL with embedded token:

```bash
# Format: https://username:TOKEN@host/repo.git
git remote set-url origin https://username:TOKEN@gitcode.com/username/repo.git
git push -u origin branch-name
```

**IMPORTANT**: Store the token securely during the session. Do not log or persist the token after the task is complete.

## Workflow

After completing the interactive setup above, proceed with:

### Step 1: Identify Version Range

Determine the upstream version range to analyze:
- **Upstream**: Newer release (e.g., v0.20.1)
- **Downstream**: Target branch (e.g., openEuler-24.03-LTS-SP3)

Example: Find patches merged between v0.19.1 and v0.20.1

### Step 2: Find Backportable Commits

1. Use `git log` to fetch commits in the upstream repository between versions
2. Filter for commits that are good backport candidates:
   - Bug fixes
   - Security patches
   - Non-breaking improvements
3. Exclude:
   - Large refactoring commits
   - Features that depend on newer dependencies
   - Commits already submitted by others (maintain a blocklist)

### Step 3: Verify Patch Applicability

For each candidate commit:
1. Checkout the target branch
2. Attempt to apply the patch using `git cherry-pick` or `git apply`
3. Resolve any conflicts manually
4. Ensure the patch compiles and tests pass

### Step 4: Create Branch and Push (CRITICAL)

For each successfully applied patch:

1. **Create new branch** with descriptive name:
   ```
   backport/<short-commit-hash>-<brief-description>
   ```
   
2. **Push to personal repository** (NOT directly to openEuler):
   ```bash
   git push -u <personal-repo-url> backport/<hash>-<desc>
   ```

3. Create a merge request from your personal branch to the target repository

### Step 5: Document

Update the SPEC.md with:
- Patch ID (e.g., Patch0023)
- Upstream commit hash
- Description
- Release version

## Common Commands

```bash
# Clone personal repository
git clone <personal-repo-url>
cd <repo-name>

# Add upstream as remote
git remote add upstream <upstream-repo-url>

# Fetch upstream tags
git fetch --all --tags

# List commits between versions
git log --oneline v0.19.1..v0.20.1

# Cherry-pick a commit
git cherry-pick <commit-hash>

# Create and push new branch to personal repo
git checkout -b backport/<hash>-<desc> <target-branch>
git push -u origin backport/<hash>-<desc>

# Check patch status
git status
git diff --stat
```

## Known Limitations

- Patches with heavy dependency changes may not apply cleanly
- Some upstream commits may depend on features not available in the target branch
- Manual conflict resolution may be required for complex patches

## Examples

### Example: Full Backport Workflow

1. User: "帮我从 sysmonitor 仓库找补丁推送到我的个人仓"
2. You ask: "请告诉我你的 git 配置信息（用户名和邮箱）？"
3. User: "user.name: u010125028, user.email: test@example.com"
4. You ask: "请告诉我你要爬取补丁的上游公共仓是什么？"
5. User: "atomgit.com/src-openeuler/sysmonitor"
6. You ask: "请告诉我你要推送的个人仓是什么？"
7. User: "gitcode.com/u010125028/sysmonitor"
8. You ask: "你想基于哪个分支进行 backport？"
9. User: "openEuler-24.03-LTS-SP3"
10. (Analysis phase - no questions needed)
11. When ready to push, ask: "请提供你的 Personal Access Token 用于推送分支"
12. User: "ghp_xxxxxxx"
13. Skill creates branch → pushes to personal repo → creates MR
14. Document each patch in SPEC.md

### Example: Filtering Already-Submitted Patches

When analyzing commits, check against a blocklist of already-submitted commits:
- Verify each candidate is not in the blocklist
- Skip blocked commits and continue searching
- Document new findings for future reference