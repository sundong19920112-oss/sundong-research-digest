# sundong-research-digest

A small scheduled digest tool: watch arXiv for new papers on liver
disease topics, rank and summarize them with the Grok API, and publish
the result as a Markdown digest.

Pure Python standard library, no dependencies. It does one thing and
is meant to grow: more sources (bioRxiv, PubMed), better ranking, and
per-topic filters are on the roadmap.

## Why this exists

Keeping up with new MASLD/MASH literature means re-running the same
searches every day. This tool automates the boring part — fetching,
filtering by date, and drafting a first-pass summary — so a human only
has to read the digest and decide what matters.

## How it works

1. `topics.json` lists the topics to watch (each with an arXiv query).
2. `digest.py` queries the arXiv API for recent papers in each topic,
   retrying transient failures with backoff.
3. If `XAI_API_KEY` is set, it asks the Grok API to rank the papers
   by relevance and write a short summary of each.
4. It writes one Markdown file per run into `digests/`.

Without an API key it still works: titles, authors and links, just
without the AI summaries.

## Usage

```bash
python3 digest.py --topics topics.json --days 7 --max-results 10
python3 digest.py --dry-run
```

Set `XAI_API_KEY` to enable Grok summaries; `GROK_MODEL` picks the
model (default: `grok-4-fast`).

## Automation

A GitHub Actions workflow (`.github/workflows/digest.yml`) runs the
digest daily and commits the result to `digests/`.

## License

MIT
