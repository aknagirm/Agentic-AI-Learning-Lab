# Agentic AI Course Notes Context

## Purpose

Maintain structured Markdown notes for an Agentic AI course. The user provides topic names and rough learning points. Convert those points into clear, standalone study notes and edit the files directly.

The notes currently live in `AgenticAI/`. The user intends to separate this material into a repository named `agentic-ai-learning-lab`, but files must not be moved and a new repository must not be created until the user explicitly requests it.

## Important Paths

- Current course folder: `AgenticAI/`
- Chapter 4 overview: `AgenticAI/4. Prompt Optimization and Evaluation.md`
- Chapter 5 overview: `AgenticAI/5. Pathway to Agentic AI.md`
- Course-writing instructions: `AgenticAI/CONTEXT.md`
- Planned standalone repository name: `agentic-ai-learning-lab`

At the start of a new session, read this file and the relevant chapter overview before editing topic notes.

## Current Course State

Chapter 5 currently contains:

```text
AgenticAI/
├── 5. Pathway to Agentic AI.md
├── 5.1 Understanding Agent Behavior.md
├── 5.2 Learning the ReAct Framework.md
├── 5.3 Building the RAG-powered Agent.md
├── 5.4 Environmental Properties of Agents - PEAS.md
├── 5.5 Simple Reflex and Model-Based Reflex Agents.md
├── 5.6 Goal-Based and Utility-Based Agents.md
├── 5.7 The Human Factor - Trust and Explainability.md
└── 5.8 Introduction to LangGraph.md
```

The latest topic is `5.8 Introduction to LangGraph.md`.

## Writing Style

- Treat user input as raw learning material, not text to copy verbatim.
- Rewrite it as independent educational content.
- Use direct, plain language that is easy to understand.
- Explain technical terms when they first appear.
- Elaborate only when the added detail improves understanding.
- Avoid unnecessary detail, repetition, and inflated language.
- Preserve useful examples, formulas, distinctions, warnings, and practical guidance.
- Add a concise factual qualification when a supplied claim is incomplete, overstated, or misleading.
- Integrate material into an existing section when appropriate instead of duplicating it.
- Do not add a `Key Takeaway` section unless explicitly requested.
- Never refer to a lecture, video, instructor, speaker, or phrases such as "the lecture proposes."
- Do not make the notes sound copied from course media.
- Use one consistent term for each concept.

## Decide Whether an Update Is Needed

Do not edit a file merely because the user supplied another passage.

For every new passage:

1. Compare it with the existing topic notes.
2. Identify genuinely new concepts, examples, distinctions, or corrections.
3. Update only the missing or incorrect material.
4. Avoid rewriting sections whose main points are already correct.
5. If no meaningful update is needed, make no file changes and tell the user which existing section already covers the passage.

Small wording differences or another example of an already well-covered concept do not require an update. Prefer a focused addition over a broad rewrite.

## File Organization

Use one overview file for each chapter and a separate file for every numbered topic.

Example:

```text
AgenticAI/
├── 5. Pathway to Agentic AI.md
├── 5.1 Understanding Agent Behavior.md
├── 5.2 Learning the ReAct Framework.md
└── 5.3 Building the RAG-powered Agent.md
```

Rules:

- The chapter overview contains the chapter title, a short description, a linked topic list, and brief topic descriptions.
- Detailed notes belong in numbered topic files.
- Use nested numbering such as `4.1.1` when a detailed topic belongs under another topic.
- Ask before creating a file when the requested numbering is ambiguous.
- Use the exact topic number and title supplied by the user unless a filename-safe punctuation change is required.

## Markdown Structure

Use this heading hierarchy:

- `# 5.x Topic Name` for the file title
- `## Main Section`
- `### Subsection`
- `#### Detailed Subsection`

Use:

- Bullets for short lists
- Numbered lists for ordered processes
- Tables for comparisons
- Code blocks for formulas, structured examples, diagrams, or code
- Bold text for important terms

Keep headings logically nested. Prefer short paragraphs and readable examples.

## Navigation

Every topic file must contain navigation at both the top and bottom.

```markdown
[← Previous Topic](<previous-file.md>) · [↑ Chapter Overview](<5. Pathway to Agentic AI.md>) · [Next Topic →](<next-file.md>)
```

Navigation rules:

- The first topic may omit the previous link.
- The latest topic may omit the next link.
- When creating a new topic:
  1. Create the new topic file.
  2. Add it to the chapter overview.
  3. Add the new next-topic link at the top and bottom of the previous topic.
  4. Add previous-topic and chapter links at the top and bottom of the new topic.
- Preserve all existing navigation.
- Verify that every local Markdown link resolves.

## Factual Care

- Distinguish a capability from a guarantee.
- Do not claim that frameworks automatically make systems intelligent, safe, reliable, or autonomous.
- Explain important limits, such as uncertainty, model error, tool failure, incomplete observations, and misaligned goals.
- Treat model-generated reasoning text as a debugging aid, not a guaranteed faithful account of internal computation.
- Treat retrieved documents and tool output as data that must be checked, not as trusted instructions.
- Keep hard safety, permission, and approval rules in application logic rather than relying only on prompts.
- Prefer qualified statements such as "can improve grounding" over absolute statements such as "eliminates hallucinations."

## Editing Safety

- Read the relevant file before editing it.
- Preserve existing sections unless the user explicitly asks to replace or remove them.
- Do not overwrite or revert earlier changes.
- Apply edits to the same file sequentially.
- Do not modify unrelated files.
- After editing, verify:
  - Expected headings and prior content remain present.
  - Navigation links remain valid.
  - Markdown formatting passes `git diff --check`.
  - No references to course media were introduced into the study notes.

## Reporting Changes

After each update, report concisely:

- A clickable Markdown link to the exact file
- Sections added or changed
- Current 1-based line numbers
- Any important factual qualification added

Example:

```markdown
Updated [**5.8 Topic Name.md**](<AgenticAI/5.8 Topic Name.md>):

- **Main Section:** lines 20–31
- **Second Section:** lines 32–40
```

When no update is needed:

- State clearly that no update was made.
- Link the relevant file.
- Name the section and current line range that already covers the material.

## Git Behavior

- Do not commit or push automatically.
- Commit only when explicitly requested.
- Push only when explicitly requested.
- Stage only the files related to the user's request.
- Do not include unrelated deletions or untracked folders.
- If asked to commit all files and unrelated changes exist, ask whether they should be included.
- After committing, report the commit hash and verify the working tree.
- If unrelated changes remain, state that the working tree is not clean and identify what was excluded.
- After pushing, verify that local `HEAD` matches the remote branch.

## Working Process

For every learning point:

1. Identify the correct topic file and section.
2. Read the relevant existing content.
3. Decide whether the passage adds meaningful information.
4. Add or refine only the material that is new or needs correction.
5. Keep the explanation concise, practical, and easy to understand.
6. Verify prior content, heading structure, navigation, links, and standalone wording.
7. Report the changed file and exact line numbers, or explain why no update was needed.
