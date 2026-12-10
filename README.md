# Skills by Bas Hennephof, from ConvertSite

AI skills by Bas Hennephof, from [ConvertSite](https://www.convertsite.com/). Starting with Jobs to Be Done for website pages.

## Available skills

- [Website Jobs to Be Done](convertsite-jobs-to-be-done/SKILL.md): work out what a website page should help its visitor do, how well the page supports that job, and what to improve.

The `convertsite-jobs-to-be-done/` directory contains a standalone edition of Bas's website Jobs to Be Done skill, with English instructions and Codex metadata in `agents/openai.yaml`. It works with any website and does not require other skills. The folder and invocation name retain their original identifier.

## What it does

- Defines the visitor's goal, the page's job, and the business outcome.
- Looks at the relevant customer journey and handoffs.
- Gives a justified Jobs to Be Done score from 1 to 5.
- Proposes a focused improvement and explains how to check it.

The score is an expert assessment, not measured conversion performance. The skill analyzes and proposes; it does not authorize rebuilding, publishing, or making real submissions.

## Use in Codex

Copy the `convertsite-jobs-to-be-done` directory into your project's `.agents/skills/` directory, or ask your skill installer to install that directory from this repository.

Then ask:

```text
Use $convertsite-jobs-to-be-done to inspect https://example.com/page.
Identify the visitor's job, the business outcome, how well the page supports
that job, and the most useful improvement. Do not change the website.
```

The assistant needs access to the page and its relevant routes to provide an evidence-based assessment. The instructions ask it to answer in your language.

## Background

The page assessment applies Jobs to Be Done thinking to websites. It is not an official Christensen Institute tool or endorsement.

- [Jobs to Be Done — Christensen Institute](https://www.christenseninstitute.org/theory/jobs-to-be-done/)
- [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)
