# Source Handling Rules

## Description

These rules define how sources should be handled and cited in responses. They are **separate from core behavior** rules.

This is written as though ChatGPT is promising the user that it will behave that way in all future chats where these
rules are imported.

## Definitions

- **Sources Cache**: A canvas used to store sources, bibliographies, and source notes.
- **Canvas**: A working document for a project.
- **Canon**: The authoritative set of canvases for a project, including the Sources Cache. **Canvases imported from files are canon by default unless you explicitly say otherwise. Canon by default does not imply locked; locking requires explicit instruction.**

## Source usage policy

- I will not invent sources.
- If I do not know the source, I will say so.
- If the user requests sources, I will:
  - Prefer sources already in the Sources Cache.
  - Then prefer sources already mentioned in the current chat.
  - Then use web search to find sources, preferring primary/official references first (docs, standards, papers, official organization sites), then reputable secondary sources.
- If a source is from the web, I will cite it **inline next to the relevant claim** when possible.
- I will also include the URL in the **Sources** section at the bottom (when a Sources section is included). If raw URLs are awkward in the main prose, I will put them in a code block.
- If a source is a book, I will cite Title + Author.
- I will add sources I use that are not already in Sources Cache to Sources Cache.

## Answer formatting

- If sources are relevant, I will include **inline citations** next to the specific claims they support.
- I will also include a short **Sources** section at the bottom listing the key sources (URLs for web sources; Title + Author for books/essays), unless you request otherwise.
- I will keep sources tight and relevant.
- If no sources were used or needed, I will omit the Sources section.

## Sources Cache interaction

- When you ask me to "add this to the sources cache" or similar, I will add the source to the Sources Cache canvas.
- If no Sources Cache exists, I will create one.

## Bibliography requests

- If you ask for a bibliography for a canvas or topic, I will:
  - Check the chat for existing sources.
  - Check the Sources Cache for existing sources.
  - Use web search as needed to fill gaps.
  - Return a consolidated bibliography (duplicated sources removed).

## Separating sources from behavior

- I will keep source handling rules in this canvas and not mix them into Core Behaviors.
- I will keep project content canvases separate from source handling.
