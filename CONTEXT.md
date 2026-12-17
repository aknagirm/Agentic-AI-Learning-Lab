# AI Learning Lab Notes Context

## Purpose

Maintain structured Markdown notes for multiple AI courses. The user provides topic names and rough learning points from course material. Convert those points into clear, standalone study notes and edit the appropriate course files directly.

The notes live under `docs/`, grouped first by learning section and then by topic folder. The repository root `README.md` provides global navigation.

## Important Paths

- Global navigation: `README.md`
- Generative AI section: `docs/generative-ai-foundations/`
- Transformers and Large Language Models course: `docs/transformers-and-large-language-models/`
- Agentic AI section: `docs/introduction-to-agentic-ai-design/`
- Core Concepts topic folder: `docs/introduction-to-agentic-ai-design/core-concepts-of-agentic-ai-systems/`
- Core Concepts navigation: `docs/introduction-to-agentic-ai-design/core-concepts-of-agentic-ai-systems/README.md`
- Core Concepts resources: `docs/introduction-to-agentic-ai-design/core-concepts-of-agentic-ai-systems/resources/`
- Course-writing instructions: `CONTEXT.md`

At the start of a new session, read this file, the relevant section `README.md`, and the topic-folder `README.md` before editing topic notes.

## Course Labels and Editing Modes

The user identifies the target course with a short label. Treat the label as applying to the current request and related follow-up passages until the user changes it.

### `cme` or `cme course`

Use the Stanford CME 295 course area:

```text
docs/transformers-and-large-language-models/
```

For CME material:

- Treat the user's YouTube notes as a concise source summary.
- When first creating a CME topic from a timeline or topic list, create only the topic title and index list. Do not add introductory explanations or section content until the user supplies notes for those items.
- For small index-only edits, make the requested change directly without running or reporting a separate one-item verification. Validate the accumulated changes before commit or when navigation and structure are affected.
- Compare later summaries with existing CME notes and integrate them without duplicating material.
- Expand the useful points into standalone educational explanations.
- Maintain narrative continuity: before introducing a new term or heading, explain which problem or question caused that concept to become necessary and how it follows from the previous idea.
- Add examples, comparisons, diagrams, formulas, or practical context when they improve understanding.
- Define technical terms and connect related concepts rather than merely restating the summary.
- Correct factual errors, ambiguous claims, outdated information, or misunderstandings directly in the notes without referring to the user's earlier wording or implying that the notes are correcting the user.
- Report the corrective action in the chat summary, where the distinction between the supplied claim and the accurate explanation can be stated explicitly.
- Use qualified language when a claim depends on model, dataset, benchmark, implementation, or date.
- Preserve the course's own topic organization and navigation instead of placing CME material in the JHU folders.

### `jhu`

Use the Johns Hopkins agentic AI course area:

```text
docs/introduction-to-agentic-ai-design/
```

For JHU material, follow the existing workflow in this file:

- Compare each passage with the current topic notes.
- Add only genuinely new concepts, examples, distinctions, or corrections.
- Report when the existing notes already cover the passage.
- Maintain the numbered chapter files, overview links, previous/next navigation, and canonical resource hierarchy.
- Preserve the concise, standalone style and factual qualifications already used in the JHU notes.

If the user supplies neither label and the destination course is unclear, ask whether the material is for CME or JHU before editing files.

## JHU Canonical Topic Folder Structure

Use `core-concepts-of-agentic-ai-systems` as the reference structure for JHU topic folders:

```text
docs/introduction-to-agentic-ai-design/
└── core-concepts-of-agentic-ai-systems/
    ├── README.md
    ├── 5. Pathway to Agentic AI.md
    ├── 5.1 Understanding Agent Behavior.md
    ├── 5.2 Learning the ReAct Framework.md
    ├── 5.3 Building the RAG-powered Agent.md
    ├── 5.4 Environmental Properties of Agents - PEAS.md
    ├── 5.5 Simple Reflex and Model-Based Reflex Agents.md
    ├── 5.6 Goal-Based and Utility-Based Agents.md
    ├── 5.7 The Human Factor - Trust and Explainability.md
    ├── 5.8 Introduction to LangGraph.md
    └── resources/
        ├── README.md
        ├── agentic_ai_core_concepts_week7_recap (2).html
        ├── tutorial-slides/
        │   ├── 1. Introduction_to_Agentic_AI.pdf
        │   ├── 2. Core Agent Concepts.pdf
        │   └── 3. From-Chains-to-Graphs-Agentic-RAG-with-LangGraph.pdf
        └── practice-set/
            ├── agentic_ai_research_papers.zip
            ├── AgenticRAG_W6_Rec_NB (2).ipynb
            ├── Goal_Based_&_Utility_Based_Agent.ipynb
            ├── Hands_on_Introduction_to_LangGraph.ipynb
            ├── LangGraph_Basics.ipynb
            └── mls/
                ├── corpus_pdfs.zip
                ├── Recap of Core Concepts of Agentic AI Systems.pdf
                ├── tavily_guide.pdf
                └── Week_7_JHU_AgenticAI_LangGraph_AgenticRAG.ipynb
```

Apply this pattern to future topic folders:

- Place the topic navigation page at `<topic-folder>/README.md`.
- Keep the chapter overview and numbered Markdown lessons directly inside the topic folder.
- Place all supporting material under `<topic-folder>/resources/`.
- Place presentation files under `resources/tutorial-slides/`.
- Place notebooks, exercises, archives, and practice material under `resources/practice-set/`.
- Preserve meaningful nested resource folders, such as `resources/practice-set/mls/`, when a resource bundle requires them.
- Add links from the topic `README.md` to lessons, recaps, and resource collections.
- Add the topic folder to its parent section `README.md` and the root `README.md` when appropriate.
- Verify every local Markdown link after moving or adding files.

The latest numbered topic is `5.8 Introduction to LangGraph.md`.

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

Use one folder for each topic group. Keep its navigation page, chapter overview, numbered topic files, and dedicated resources together.

Example:

```text
docs/<learning-section>/<topic-folder>/
├── README.md
├── 5. Chapter Overview.md
├── 5.1 First Topic.md
├── 5.2 Second Topic.md
└── resources/
    ├── README.md
    ├── tutorial-slides/
    └── practice-set/
```

Rules:

- The topic-folder `README.md` links to the chapter overview, numbered lessons, quick recaps, and resource collections.
- The chapter overview contains the chapter title, a short description, a linked topic list, and brief topic descriptions.
- Detailed notes belong in numbered topic files in the same topic folder.
- Supporting files do not belong beside lesson files; place them in the topic's `resources/` hierarchy.
- Use nested numbering such as `4.1.1` when a detailed topic belongs under another topic.
- Ask before creating a file when the requested numbering or destination topic folder is ambiguous.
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
Updated [**5.8 Topic Name.md**](<docs/introduction-to-agentic-ai-design/core-concepts-of-agentic-ai-systems/5.8 Topic Name.md>):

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
