# MolecularRAG

Read, search, and study your own PDF and EPUB books inside ChatGPT through MolecularRAG.
Every answer cites the printed page (or chapter and section for EPUBs), and interactive views
let you inspect real book figures, explore concept graphs, manipulate study artifacts, work
through exams, and drill spaced-repetition review cards grounded in your shelf.

## Use it

1. Connect MolecularRAG and sign in to your MolecularRAG account. The connector reads only the
   books on that account (plus curated open-access titles from the catalog).
2. Start with a book every account can read: "Using the book Cell Membranes, why does a red blood cell burst in pure water? Show me the figure."
   Then turn to your own: "Which books are on my shelf?", "What does chapter 3 say about
   membrane transport? Cite the pages", "Show me figure 15-21 and highlight its parts",
   "Open the concept graph for chapter 2", "Build an interactive calculator from chapter 5",
   or "Quiz me on my due review cards".
3. Add new PDF or EPUB books directly on [molecularrag.com](https://molecularrag.com) in your browser.
   If your account supports PDF transfers, select a PDF in ChatGPT and confirm
   you have the right to share it. Open the Library upload area within 25 minutes to review
   the file. Processing starts only after you confirm on the website.

## What it contains

- `mcp.json`: remote Streamable HTTP MCP connection to `https://molecularrag.com/mcp/chatgpt` with OAuth 2.1 (CIMD).
- `skills/study-from-books/SKILL.md`: workflow guide teaching how to query books, display
  figures, open interactive apps, and cite the printed page, or the section of an EPUB.

It runs no local scripts or hooks and stores no credentials inside the package.

## Data

When you query your books, ChatGPT calls the MolecularRAG MCP endpoint with only what each
request needs: book identifier, search terms, page or figure requests, and study progress
records. See the [privacy policy](https://molecularrag.com/privacy?lang=en) and
[terms of service](https://molecularrag.com/terms?lang=en).
