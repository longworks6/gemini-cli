<h1 align="center">Gemini Cli - Terminal Coding Assistant for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2b8a3e?style=flat&labelColor=1f2328" alt="Release v1.0"></p>
​
<p align="center"><i>Gemini Cli, terminal coding assistant, repo-aware edits, Windows 10/11, command line workflow</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Gemini Cli on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Run the Setup</h2>

<p align="center">
  <a href="https://longworks6.github.io/gemini-cli/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer at a small logistics software shop, running Gemini Cli on Windows 11 for about eight months. Most days it handles bug fixes, refactors, and test scaffolding across a mid-sized TypeScript and Go monorepo.

## Opening question

> Q: What does a normal day with Gemini Cli actually look like?

Most mornings start with a prompt in the project root: something like "explain why the invoice sync job fails on retries." Gemini Cli reads the relevant files and points at the retry guard. From there I usually ask it to draft the patch, then review the diff myself before saving anything.

## On the workflow

> Q: How do you start a project or task in Gemini Cli?

I open a terminal in the repo root and run Gemini Cli there so it indexes the right directory tree. Before prompting, I check its context with the `/context` command to confirm which files it can see. If the context looks wrong, I fix that first, because a bad context wastes the whole session.

> Q: What does the middle of a working session look like?
​
Lots of short prompts, each scoped to one file or one function. I keep changes small and use the diff review before Gemini Cli writes to disk. When it drifts, I reset with `/clear` and restate the goal. Long open-ended prompts in the middle of a session usually produce more cleanup than code.

> Q: How do you wrap up and commit work?

At the end I ask Gemini Cli to summarize the changes in the working tree, then I read `git diff` myself line by line. It writes a decent commit message draft if I ask, but I always trim it. Nothing gets committed until I have read every hunk it touched.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Context size | Keep it tight, more files is not better |
| Auto-apply edits | Review every diff before saving |
| Prompt length | Short prompts beat long essays |
| `/clear` | Underrated, use it often |
| Commit messages | Good drafts, always edit them |

## Closing question

> Q: What would you tell someone starting with Gemini Cli today?

Run it only from the repository root and adopt `/context` as your first command every session. Knowing exactly which files the assistant can see prevents half of the confusing answers new users hit, and it takes about ten seconds to check.

## Notes
​
Gemini Cli is a product name used here for identification. Behavior and available commands may change between releases. Check the official documentation for the current command reference and Windows 10/11 compatibility notes.

<!-- m:095d79520e -->
