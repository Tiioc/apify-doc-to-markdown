# Documents to Markdown (Apify Actor)

**Turns PDF, Word and PowerPoint files (and scanned pages) into clean Markdown. For people building AI search and chatbots who need their documents in a format AI tools can read.**

Live on the Apify Store: [apify.com/tedock/doc-to-markdown](https://apify.com/tedock/doc-to-markdown)

![Store page](assets/store-page.png)

*Built by directing AI (Claude); I design, test and run it.*

Turns PDF, Word (DOCX) and PowerPoint (PPTX) files into clean Markdown for AI tools and search. Scanned PDFs and photos of pages are read with OCR. It keeps headings, lists and simple tables, and can split a document into page-numbered chunks with token counts, ready for RAG and vector databases.


> This repo is a showcase of what the tool does. The code is not published here.

## What it does

- Converts **PDF, DOCX and PPTX** to Markdown. The file type is detected from the contents, not the file name.
- Keeps **headings, bullet and numbered lists, and simple tables**. Two-column pages are read in order, and repeated headers, footers and page numbers are removed.
- Reads **scanned PDFs and images** (PNG, JPEG, BMP, WebP) with OCR (English).
- Takes **direct links**, arXiv paper pages, Google Docs and Slides links, and Google Drive / Dropbox share links set to "Anyone with the link".
- Splits output into **chunks** that follow the headings, with page numbers and token counts, or returns one row per chunk.
- Gives plain-language errors for files it can't convert.

## Example input

```json
{
  "urls": [{ "url": "https://arxiv.org/pdf/1706.03762" }],
  "chunkTokens": 400
}
```

Other options: `outputMode`, `chunkOverlapTokens`, `includePageMarkers`, `includeSpeakerNotes`, `maxPagesPerFile`, `maxFileSizeMb`, `concurrency`.

## Example output

One dataset row per file (shortened):

```json
{
  "status": "success",
  "format": "pdf",
  "pageCount": 15,
  "tables": 10,
  "markdown": "# Attention Is All You Need\n\n## Abstract\n\nThe dominant sequence transduction models...",
  "chunks": [
    { "text": "## 3 Model Architecture ...", "tokens": 388, "headings": ["3 Model Architecture"], "pageStart": 3, "pageEnd": 3 }
  ]
}
```

Markdown it produced from small test files:

```markdown
## Pricing

| Plan | Users | Price |
| --- | --- | --- |
| Basic | 5 | $10 |
| Team | 25 | $40 |
| Enterprise | Unlimited | Custom |
```

```markdown
## Slide 2: Highlights

- Revenue up 12%
  - North region led growth
- Churn down to 2%

> **Speaker notes:** Mention the new pricing launched in March.
```

## Pricing

Pay per use on Apify, no start fee:

| What | Price |
|---|---|
| Each document converted (up to 100 pages) | $0.003 |
| Each scanned page read with OCR | $0.005 |

Failed files, blank or unreadable scans and unsupported files are free. Longer files count as one document per started 100 pages.

## Honest limits

- Complex tables (merged header cells, multi-line cells, footnote marks) can come out misaligned. Check important tables.
- OCR reads English as plain paragraphs. Tables in scans come out as lines of text, and blurry scans can misread numbers and names.
- Old `.doc` / `.ppt` files, Excel files and password-protected PDFs are not supported.
- Links must be publicly reachable.

## Links

- Apify Store page: https://apify.com/tedock/doc-to-markdown
- More tools: https://tedock.netlify.app
