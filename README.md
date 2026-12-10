# Skills by Bas Hennephof

A collection of AI skills, starting with Jobs to Be Done for website pages.

## Available skills

- [ConvertSite Jobs to Be Done](convertsite-jobs-to-be-done/SKILL.md): work out what a website page should help its visitor do, how well the page supports that job, and what to improve.

The `convertsite-jobs-to-be-done/` directory is an unchanged copy of Bas's original skill, including its Dutch instructions and Codex metadata in `agents/openai.yaml`.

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

## ConvertSite workflow references

This is the original ConvertSite-oriented skill, not a rewritten standalone edition. It mentions other skills used in ConvertSite workflows: `convertsite-usecase`, `convertsite-website-diagnosis`, and `convertsite-interaction-flow`. Those skills are not included here. Some workflow instructions require them; this repository does not supply their implementation.

The original also names Fundamentals' conversion dock and Marble's rolling marble with a choice menu as project examples. Those are examples, not mandatory design patterns.

## Background

The page assessment applies Jobs to Be Done thinking to websites. It is not an official Christensen Institute tool or endorsement.

- [Jobs to Be Done — Christensen Institute](https://www.christenseninstitute.org/theory/jobs-to-be-done/)
- [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)
