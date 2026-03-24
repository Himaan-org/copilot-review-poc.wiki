# GitHub Copilot as a PR Reviewer - POC Documentation

A proof-of-concept demonstrating how to integrate GitHub Copilot as an automated pull request reviewer using the Databricks Asset Bundle (`default_python`) as sample code.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Requirements](#requirements)
- [Repository Setup](#repository-setup)
- [How to Add Copilot as a PR Reviewer](#how-to-add-copilot-as-a-pr-reviewer)
- [Understanding Copilot's Review Behavior](#understanding-copilots-review-behavior)
- [Customizing Copilot Reviews](#customizing-copilot-reviews)
- [Automatic Reviews](#automatic-reviews)
- [Limitations](#limitations)
- [References](#references)

---

## Overview

GitHub Copilot can review code in pull requests and provide inline feedback, suggested fixes, and comments - similar to a human reviewer. This POC demonstrates that capability using a real-world Databricks Asset Bundle project as the codebase.

> **Note:** Copilot always leaves a **"Comment"** type review. It does **not** leave "Approve" or "Request Changes" reviews, meaning it does not block merging and does not count toward required approvals.

---

## Prerequisites

### 1. GitHub Account
- A personal or organizational GitHub account
- Access to [github.com](https://github.com)

### 2. GitHub Copilot License
Copilot code review is a **premium feature** and requires one of the following plans:

| Plan | Code Review Supported |
|---|---|
| Copilot Free | ❌ Not included |
| Copilot Pro | ✅ Yes |
| Copilot Pro+ | ✅ Yes |
| Copilot Business | ✅ Yes |
| Copilot Enterprise | ✅ Yes |

> For personal accounts, a **30-day free trial of Copilot Pro** is available at [github.com/features/copilot](https://github.com/features/copilot).

> **Organization members without a Copilot license** can use Copilot code review only if an enterprise administrator or organization owner enables it, and only on Copilot Business or Copilot Enterprise plans. See [official docs](https://docs.github.com/en/copilot/concepts/agents/code-review#copilot-code-review-without-a-copilot-license).

### 3. Git Installed Locally (or on VM)
- Git for Windows / Linux / macOS
- Configure identity before committing:
```bash
git config --global user.email "your-email@example.com"
git config --global user.name "your-github-username"
```

### 4. GitHub Personal Access Token (PAT)
Required for pushing code via HTTPS. Generate one at:
`GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)`

Minimum scopes required: `repo`

---

## Requirements

### Platform Support
Copilot code review is supported on:

| Platform | Supported |
|---|---|
| GitHub.com (Web) | ✅ |
| GitHub Mobile | ✅ |
| Visual Studio Code | ✅ |
| Visual Studio | ✅ (v17.14 or later) |
| JetBrains IDEs | ✅ |
| Xcode | ✅ (Copilot Chat extension v0.41.0+) |

### Policy Requirements (for Organizations)
If you are part of an organization, the organization owner must enable the **Copilot code review** policy:

`Organization Settings → Copilot → Policies → Copilot code review → Enabled`

### Files Excluded from Review
Copilot will **not** review the following file types:
- Dependency management files (e.g., `package.json`, `Gemfile.lock`)
- Log files
- SVG files

---

## Repository Setup

### Step 1 - Clone the Databricks Bundle Examples
```bash
git clone https://github.com/databricks/bundle-examples.git
```

### Step 2 - Clone your POC repository
```bash
git clone https://github.com/<your-username>/copilot-review-poc.git
cd copilot-review-poc
```

### Step 3 - Create a feature branch
```bash
git checkout -b feature/databricks-default-python
```

### Step 4 - Copy the `default_python` folder
```bash
cp -r ../bundle-examples/default_python ./default_python
```

### Step 5 - Commit and push
```bash
git add default_python/
git commit -m "Add Databricks default_python bundle example"
git push origin feature/databricks-default-python
```

### Step 6 - Open a Pull Request
On GitHub.com, navigate to your repository and click **"Compare & pull request"** for the `feature/databricks-default-python` branch, then click **"Create pull request"**.

---

## How to Add Copilot as a PR Reviewer

### Via GitHub Web (Recommended)

1. Open the pull request on [github.com](https://github.com)
2. In the right sidebar, click the **gear icon ⚙️** next to **"Reviewers"**
3. Type **`Copilot`** in the search box
4. Select **Copilot** from the dropdown
5. Copilot will begin reviewing - this typically takes **less than 30 seconds**
6. Scroll down on the PR to read Copilot's inline comments and suggestions

### Via GitHub Mobile

1. Open the pull request in the GitHub Mobile app
2. Scroll to the **Reviews** section and expand it
3. Tap **Request Reviews**
4. Add Copilot as a reviewer, then tap **Done**

### Requesting a Re-review
After pushing new commits, Copilot does not automatically re-review. To request a re-review:
- Click the **refresh icon** next to Copilot's name in the **Reviewers** menu

---

## Understanding Copilot's Review Behavior

| Behaviour | Details |
|---|---|
| Review type | Always **"Comment"** - never "Approve" or "Request Changes" |
| Blocks merging | ❌ No |
| Counts toward required approvals | ❌ No |
| Re-reviews automatically on new push | ❌ No (must request manually) |
| Responds to comments | ❌ No - comments you add are visible to humans only |
| Average review time | < 30 seconds |

---

## Customizing Copilot Reviews

You can guide Copilot's review focus by adding a custom instructions file to your repository.

### Repository-wide Instructions
Create `.github/copilot-instructions.md`:

```markdown
When performing a code review, focus on error handling and edge cases.
When performing a code review, flag any missing input validation.
When performing a code review, suggest improvements for code readability.
```

### Path-specific Instructions
Create files under `.github/instructions/**/*.instructions.md` to apply rules only to specific file paths.

> For more details, see [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot).

---

## Automatic Reviews

By default, Copilot only reviews a PR when manually assigned. Automatic reviews can be configured:

| Who | Capability |
|---|---|
| Individual (Pro/Pro+) | Auto-review all PRs they create |
| Repository owner | Auto-review all PRs in the repository |
| Organization owner | Auto-review PRs across some or all repositories |

### Triggers for Automatic Reviews
- When a PR is opened as **"Open"** (not draft)
- First time a **Draft PR** is switched to **"Open"**
- Optionally: every time a new commit is pushed (configurable)

> To configure automatic reviews, see [Configuring automatic code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/agents/copilot-code-review/configuring-automatic-code-review-by-copilot).

---

## Limitations

- Copilot is **not guaranteed** to spot all issues - always supplement with a human review
- Copilot **cannot approve** PRs or block merges
- Copilot code review is **not available in IDEs** for users without a Copilot license
- Model switching is **not supported** for code review
- Once your monthly **premium request quota** is exhausted, code reviews are unavailable until the quota resets

---

## References

| Resource | Link |
|---|---|
| Using GitHub Copilot Code Review | [docs.github.com](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review) |
| About GitHub Copilot Code Review | [docs.github.com](https://docs.github.com/en/copilot/concepts/agents/code-review) |
| Copilot Code Review without a License | [docs.github.com](https://docs.github.com/en/copilot/concepts/agents/code-review#copilot-code-review-without-a-copilot-license) |
| Configuring Automatic Code Review | [docs.github.com](https://docs.github.com/en/copilot/how-tos/agents/copilot-code-review/configuring-automatic-code-review-by-copilot) |
| Adding Repository Custom Instructions | [docs.github.com](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot) |
| Databricks Bundle Examples | [github.com/databricks/bundle-examples](https://github.com/databricks/bundle-examples) |
| GitHub Copilot Plans | [github.com/features/copilot/plans](https://github.com/features/copilot/plans) |

---

> **POC Environment:** This POC was set up on an Azure VM (`vm-copilot-poc`) using Windows Server with Git for Windows, accessing GitHub via browser since the local corporate laptop had GitHub access restricted.