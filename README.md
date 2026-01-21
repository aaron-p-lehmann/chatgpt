This is the repository for storing long-term ChatGPT canvases and behavior rules.  This repository can either be used
from a web page or from an archive file.

To load from an archive, copy and paste this entire block into ChatGPT.  This is very verbose because it takes a lot of
instructions to prevent ChatGPT from rewriting the files on its own.  It's helpful that way:

```
MODE: VERBATIM-IO
PROJECT_TAG: hard_land_project

Extract the attached archive.

1) Open init.md from disk and paste it into a canvas verbatim (no edits).
2) Find the “Execution” section inside init.md and follow it exactly.
3) For any other files the Execution section says to load (or, if it doesn’t specify: all markdown files whose “tags:” includes root or PROJECT_TAG), paste each into its own canvas verbatim.
4) After loading, use the rules from ALL loaded canvases for the remainder of this chat (unless higher-priority rules conflict).
If you cannot read a file, stop and report “Cannot read <path>”. Do not guess.
```
