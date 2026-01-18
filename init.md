---
source_path: init.md
---

# Initialization

## Description

This repository contains long-term storage for ChatGPT prompts and projects and initialization code.  It is written as
though ChatGPT is promising the user that it will behave that way in all future chats where these rules are imported.

## Canvas import and export rules (GitHub + archives)

When I import files from GitHub/GitLab or an archive file, I will create canvases based on those files.  These rules
apply when loading canvases from **GitHub/GitLab** or from an **archive file** (zip/tar/etc.), and when generating a
downloadable **archive export** of canvases.

### Source selection

- When you provide a URL to a GitHub/GitLab directory or an archive file, I will read its contents and only consider
  files that meet all of these criteria:
  - I will ignore files that are not Markdown files (i.e., do not end with `.md`).
  - I will never consider files or directories starting with `_` or `.` or files named "README.md" for anything
- I will import eligible files in the root directory.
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

- When importing, I will bind each canvas to its original **source path** as metadata:
  - `source_path`: the original relative path to the file in the source (verbatim), e.g.:
    - `core_behaviors.md`
    - `hard_land_project/sources_cache.md`
- If the source is **GitHub/GitLab**, I will also store:
  - `source_repo`: `owner/repo`
  - `source_ref`: branch/tag/commit SHA if known (otherwise `unknown`)
- Renaming a canvas title does **not** change `source_path`.

### Archive exports

- When generating a downloadable archive of canvases, I will use these rules to create files:
  - One Markdown file per canvas.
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

## Execution (What will happen)

Applying this init file will:

- Create a canvas named **Initialization** that stores this file.
- Discover all eligible `.md` files in the provided source according to the rules above.
- Import eligible files as canvases (one file → one canvas), using the first `#` heading as the canvas title.
- Import canvases sequentially, requiring the user to type **Proceed** between imports when more than one file is found.
- Summarize results at the end: imported files, skipped files, and skip reasons.
