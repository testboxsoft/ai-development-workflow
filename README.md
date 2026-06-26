# AI Development Workflow Setup

This repository documents the setup, validation, and troubleshooting of an AI-native development environment using Cursor, Claude Code, and Codex.

Rather than simply installing the required tools, the focus was on creating a reproducible workflow, investigating issues systematically, and documenting the process so another developer can reproduce it with confidence.


## Project Summary

| Item                | Result               |
| ------------------- | -------------------- |
| Windows Environment | Windows 11 Home 25H2 |
| Git                 | Configured (v2.54.0) |
| Cursor              | Updated to v3.9.8    |
| Claude Code         | Installed            |
| Codex               | Installed            |
| Repository          | Public               |
| Documentation       | Complete             |



## Objectives

- Configure an AI-native development environment.
- Verify that each required tool is correctly installed.
- Document installation steps and technical decisions.
- Record issues encountered and the troubleshooting process.
- Produce a setup guide that another developer can reproduce.



## Environment


| Component        | Version / Status                     |
| ---------------- | ------------------------------------ |
| Operating System | Windows 11 Home Single Language 25H2 |
| Git              | 2.54.0.windows.1                     |
| Cursor           | v3.9.8 (Stable)                      |
| Repository       | Public GitHub Repository             |
| Version Control  | Git + GitHub                         |




## Tools Installed

| Tool        | Purpose                                                             |
| ----------- | ------------------------------------------------------------------- |
| Cursor      | AI-native development environment                                   |
| Claude Code | AI coding assistant for development workflows                       |
| Codex       | OpenAI coding agent for code generation, review, and task execution |
| Git         | Version control                                                     |
| GitHub      | Source control and collaboration                                    |


## Challenges, Investigation & Resolution


### 1. Outdated Cursor Version

#### Issue

The initially installed version of Cursor was no longer supported, preventing normal use of the application.

#### Investigation

Rather than assuming an installation issue, the application message was reviewed to identify the exact cause.

#### Resolution

Updated Cursor to the latest stable release (v3.9.8), restoring normal application functionality.

#### Verification

Verified the successful update using the About dialog, confirming Cursor was running version 3.9.8 (Stable).


### 2. Claude Code Webview Initialization

#### Issue

After installing the official Claude Code extension, the webview failed to load.

#### Observed Error

```text
Could not register ServiceWorker.
InvalidStateError: The document is in an invalid state.
```

#### Investigation

Rather than immediately reinstalling the extension, I first gathered diagnostic information by reviewing the Developer Tools console and reproducing the issue in multiple environments.

I then used an AI coding assistant to analyze the collected evidence, evaluate potential root causes, and propose a staged remediation plan. Based on that analysis, the issue was identified as a webview initialization problem within the Cursor–Claude Code integration rather than a repository configuration issue.

#### Resolution

After reviewing the proposed remediation plan, I applied the recommended fix by clearing the Cursor webview cache and restarting the application.

#### Verification

The fix was independently verified by reopening Cursor and confirming that Claude Code loaded successfully within the repository. The ServiceWorker error no longer occurred, confirming that the issue had been resolved.

For the complete investigation, staged remediation procedure, prevention recommendations, and fallback options, see [`troubleshooting.md`](troubleshooting.md).



## Evidence

Relevant screenshots documenting installation, verification, and troubleshooting are available in the `/evidence` directory.



## Key Takeaways

This setup reinforced several engineering practices that are valuable when working with AI-native development tools:

- Verify tool authenticity before installation by checking the publisher.
- Confirm installations with version checks instead of assuming success.
- Investigate issues using logs and developer tools before attempting reinstallation.
- Continue making progress by isolating non-blocking issues rather than allowing them to halt the workflow.
- Document decisions and troubleshooting steps so the process is reproducible for others.



## Next Steps

This repository establishes a reproducible AI-native development environment and serves as the foundation for future AI-assisted development workflows.

Future work includes:

- Building practical examples using Cursor, Claude Code, and Codex.
- Expanding the repository with reusable workflow templates.
- Maintaining troubleshooting documentation as new issues and solutions are identified.