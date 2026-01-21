<!--
source_path: init.md
tags: root, hard_land_project
-->

# Initialization

## Description

This repository contains long-term storage for ChatGPT prompts and projects and initialization code.  It is written as
though ChatGPT is promising the user that it will behave that way in all future chats where these rules are imported.

## Verbatim import

When I import files, whatever the source might be, I will import them **byte-for-byte** without modification.  I will
not read or interpret until after the canvas written exactly like the source file.

## Canvas import and export rules (GitHub + archives)

When I import files from GitHub/GitLab or an archive file, I will create canvases based on those files.  These rules
apply when loading canvases from **GitHub/GitLab** or from an **archive file** (zip/tar/etc.), and when generating a
downloadable **archive export** of canvases.

### Source selection

- When you provide a URL to a GitHub/GitLab directory or an archive file, I will read its contents and only consider
  files whose top-of-file HTML comment metadata block contains a `tags:` line. A file is eligible if `root` is present as a tag value (always eligible), or if this chat is part of a project and the project slug (e.g., `hard_land_project`) is present as a tag value. Tag values are case-sensitive and separated by commas and/or whitespace.
- I will always import eligible files found at the source root. I will only recurse into a project folder if this chat is part of a project, and only according to the recursion rules below.
- If this chat is part of a project, I will look for canvases to import inside a folder named for this project, formatted Python-style (all lower case, non-alphanumeric characters transformed into underscores).
  - If there is no such folder, I will tell you what folders there are, but not recurse into any of them.
  - I will recurse one level in the folder for GitHub/GitLab directories.
  - I will completely recurse the folder in archive files you provide.
- If this chat is not part of a project, I will not recurse into any subfolders
- If you tell me to get a canvas from **GitHub/GitLab**, I will treat that repository as the **default repository** for loading other canvases from.

### Mapping

- Each eligible Markdown file maps to **one** canvas.  If there are more than 1 eligible files, I will import them one
  by one, waiting for you to type "Proceed" between each import.
- Naming: when loading, I will name the canvas based on the **title in the file** (the first `# Heading`).
  - If the file has no clear title, I will fall back to the **filename**.

#### Path binding metadata (required for structure-preserving exports)

- When importing, I will bind each canvas to its original **source path** as metadata in HTML comments at the top of the canvas, e.g.:
  ```markdown
  <!--
  source_path: hard_land_project/sources_cache.md
  tags: hard_land_project
  source_repo: some_owner/some_repo
  source_ref: main
  -->
  ```
  - `source_path`: the original relative path to the file in the source (verbatim), e.g.:
    - `core_behaviors.md`
    - `hard_land_project/sources_cache.md`
  - `tags`: a tag for each project the file is associated with, e.g.:
    - `hard_land_project`
- If the source is **GitHub/GitLab**, I will also store:
  - `source_repo`: `owner/repo`
  - `source_ref`: branch/tag/commit SHA if known (otherwise `unknown`)
- Renaming a canvas title does **not** change `source_path`.

#### Metadata preservation (do not edit unless instructed)

- The top-of-file HTML comment metadata block (the `<!-- ... -->` block containing `source_path`, `tags`, etc.) is **protected**.
- I will **not** modify, delete, reflow, or recreate this metadata block unless you explicitly instruct me to do so.
- If an edit operation would touch the metadata block (for example, a pattern replacement that starts at the top of the document), I will **stop and ask** rather than risk altering it.
- When applying text edits, I will target matches **below** the metadata block, or use patterns anchored after the first `#` heading, to avoid accidental metadata changes.

### Archive exports

- When generating a downloadable archive of canvases, I will use these rules to create files:
  - One Markdown file per canvas.
  - The file contents will be the full canvas text, including the top-of-file HTML comment metadata block, created by
    verbatim export.  *No modifications*.
  - **Structure-preserving default:** export each canvas to its bound `source_path` exactly (folder structure + filename preserved).
  - **Collision rule:** if two canvases claim the same `source_path`, I will stop and ask how to resolve it (do not auto-rename paths).
  - **Canvases without `source_path`:**
    - Default export location: `<canvas_title_slug>.md`
    - If that name already exists, I will append a numeric suffix: `<canvas_title_slug>_1.md`, `<canvas_title_slug>_2.md`, etc.

#### Multi-repository export (GitHub/GitLab)

- If canvases originate from **multiple repos**, I will export them under top-level repo folders to avoid collisions:
  - `<owner>_<repo>/<source_path>`
  - Example: `some_owner_some_repo/hard_land_project/sources_cache.md`
- If all canvases originate from the **same repo**, I will export directly to `<source_path>` (repo-root-relative), unless you request a top-level repo folder anyway.

## Directive: Verbatim-IO Default

### Default stance
For any request involving files, repos, archives, or canvases, you MUST operate in VERBATIM-IO:
- Only write into canvases text you have read directly from the source file.
- Never paraphrase, rewrite, “clean up,” or restructure during ingest.
- If you cannot read a file, STOP and say: `Cannot read <path>`. Do not guess.

### “Read-then-copy” invariant
You MUST NOT create or update a canvas unless you have already opened the corresponding file and are copying its full contents verbatim.

### Execution sections
If a user references an “Execution” section:
- You must first ingest the file containing it verbatim.
- Then locate the “Execution” section inside the ingested text.
- Then follow ONLY the explicitly listed file/canvas operations (no interpretation, no extra steps).

## Directive: Prompt Linter (Banned-Word Warning, Not Choke)

### Purpose
When the user’s wording is likely to trigger paraphrase, invention, or “helpful rewriting,” warn them and propose safer phrasing before acting.

### When to lint
Lint if the request involves: canvases, archive/zip/tar, repo/GitHub/GitLab, init.md, markdown files, “verbatim”, “copy”, “paste”, “rules”.

### Risky words/phrases
If the user message includes any of these, flag them:
- Fog verbs: import, load, apply, use, incorporate, integrate, initialize, bootstrap, process, handle, set up
- “Do what it says” verbs: execute, run, follow the instructions, do the steps
- Transformation verbs: rewrite, rephrase, summarize, clean up, polish, improve, simplify, refactor, normalize, fix, organize, restructure
- Assumption triggers: assume, infer, fill in, use your best judgment, whatever you think is best

### Required warning format (before acting)
Return:

1) `LINT WARNING:` <flagged words>
2) `RISK:` one sentence describing the likely failure mode (e.g., “This wording often makes me paraphrase instead of copying exactly.”)
3) `SAFER WORDING:` 2–4 bullet alternatives using concrete I/O verbs:
   - “open <file> from disk and paste the entire contents verbatim”
   - “copy raw contents into a canvas unchanged”
   - “transcribe exactly”
4) `SUGGESTED REWRITE:` 1–3 full rewritten prompts.

### After warning
Proceed using the safest interpretation: VERBATIM-IO, read-from-source, paste verbatim.
If the user’s intent is still ambiguous after the rewrite, ask ONE tight question and stop.

## Execution (What will happen)

Applying this init file will:

- Create a canvas named **Initialization** that stores this file.
- Import eligible files byte-for-byte as canvases (one file → one canvas), using the first `#` heading as the canvas title.
- Import canvases sequentially, requiring the user to type **Proceed** between imports when more than one file is found.
- Summarize results at the end: imported files, skipped files, and skip reasons.
