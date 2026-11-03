# Ovia Inc — Token Reducer

We built this repository as a small, practical utility for working with large text files: reduce words from large text files so the text that remains is shorter, cleaner, and easier to feed into language models and analysis pipelines.

Context is a budget. Every word sent to a model costs time, tokens, and attention, and long documents often carry repeated filler that adds cost without adding meaning. We keep this repo open as a concrete, working example of that idea at the smallest scale — one Python function and one browser page, described exactly as they stand.

**Our main site:** https://oviainc.github.io/ai-services/

**Try the web page live:** https://oviainc.github.io/token_reducer/

## What is in this repository today

This is an early, small repository — we describe it exactly as it stands:

- `token_reducer.py` — a Python function, `token_reducer(file_path)`, that reads a text file, splits the text into words, removes a small set of common stop words (`and`, `the`, `is`, `in`, `to`, `of`), and returns the reduced text as a single string.
- `index.html` — a standalone browser page titled “Character Chunk Separator”, served at https://oviainc.github.io/token_reducer/ — paste text in, and the page removes all whitespace and splits the result into chunks of 3,995 characters, each with a copy button, for moving large text into tools with per-message limits.
- `README.md` — this file

There is no `requirements.txt`, no `CONTRIBUTING.md`, and no `LICENSE` file in this repository today. The Python function uses only the Python standard library, so no extra packages are needed to run the function as it stands. An earlier version of this README described stemming, lemmatization, synonym replacement, and n-gram analysis — those techniques are not in the current code, and this README now matches the code exactly. Anything added here will be documented in this README as it lands, with its purpose and how to run or read it.

## How to use the Python utility

```python
from token_reducer import token_reducer

# Reads the file, removes the stop words listed in the function,
# and returns the reduced text as a string
result = token_reducer("path/to/your/file.txt")
print(result)
```

Clone the repository, place a text file alongside `token_reducer.py` (or pass a full path), and call the function as shown. To extend the reduction, edit the `stop_words` set inside `token_reducer.py` — the function is deliberately small and readable so the list and the logic stay easy to adapt to a specific dataset or workflow.

## How to use the web page

Open https://oviainc.github.io/token_reducer/, paste text into the box, and select “Separate Text”. The page returns numbered extracts showing the character range of each chunk, with a copy button on each extract. The page runs entirely in the browser.

## How this fits our work

- **Context engineering** — this repo is context engineering in miniature: deciding what text earns a place in the context window, removing filler before a model ever sees the text, and chunking long material so each piece fits the limits of the tool that receives it.
- **AI agents** — agents read documents, logs, and tool output all day. Small, predictable reduction steps before that material reaches a model keep agent runs faster, cheaper, and easier to audit.
- **Business intelligence and data** — preparing text for analysis follows the same discipline: clean, reduced, reproducible input produces results that can be explained and checked, whether the next step is a model, a search index, or a report.
- **Virtual production** — scripts, briefs, and production documents are long text by nature. Chunking and reduction help move that material between writing, review, and generation tools without manual cutting and pasting.

## Related repositories

- [ai-services](https://github.com/Oviainc/ai-services) — our flagship site: AI agents, machine learning in production, and AI products for business
- [machine-learning-engineering](https://github.com/Oviainc/machine-learning-engineering) — the engineering bridge that turns models and experiments into reliable, monitored systems
- [artificial-intelligence](https://github.com/Oviainc/artificial-intelligence) — broader artificial intelligence exploration, learning, and reference work, including the guide set built there
- [data-science](https://github.com/Oviainc/data-science) — data science foundations: data preparation, analysis, and business intelligence

## Working with us

Start from our site: https://oviainc.github.io/ai-services/ — the contact form there is the fastest way to reach us.

## License

No licence file is present in this repository today. An earlier README referred to the MIT License, but no `LICENSE` file was ever added, so no licence is claimed here until a licence file is added and verified. The licence decision is flagged for review.

---

Ovia Inc — Artificial Intelligence & Context Engineering. Based in Canada, working wherever the work is.
