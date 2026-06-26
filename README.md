<p align="center"><img src=".github/social.png" alt="news-bias-analyzer" width="100%"></p>

# News Bias Analyzer

A command-line tool that compares how multiple outlets frame the same story, then
prints a sentiment and framing breakdown plus a neutral summary with the loaded
language stripped out. Built on Gemini.

CS485 "Build with AI" project (#12).

## Why

Two articles can report the same event and leave you with opposite impressions.
This tool puts the sources side by side in a single model call so the analysis is
genuinely comparative: it surfaces the wording differences, what each source
emphasizes versus downplays, and who gets cast as hero, villain, or victim. The
final section rewrites the story as one balanced paragraph.

## Dependencies

- Python 3.9+
- [`google-genai`](https://pypi.org/project/google-genai/) (the current Gemini SDK)
- A free Gemini API key from https://aistudio.google.com/app/apikey

## Setup

```
pip install -r requirements.txt
```

Set the API key:

```
export GEMINI_API_KEY=your_key       # macOS / Linux
set GEMINI_API_KEY=your_key          # Windows cmd
$env:GEMINI_API_KEY="your_key"       # PowerShell
```

## Run

```
python main.py examples/article1.txt examples/article2.txt
```

You can pass more than two files; each should be plain text. Three sample
articles about a Federal Reserve rate hike ship in `examples/` (pro-business
framing, labor framing, and a neutral one) so you can try it without sourcing
your own.

## Output

Markdown to stdout, in three sections:

1. **Per-Article Analysis** sentiment, tone, loaded language (quoted), and framing per source
2. **Perspective Comparison** wording differences, emphasis, and who is framed as hero/villain/victim
3. **Balanced Summary** a single neutral paragraph with loaded language removed

## How it works

The whole tool is one Python script (`main.py`) making a single Gemini call:

1. Read 2+ article text files from the command line (standard library I/O only).
2. Concatenate them into one prompt so the model can compare across sources in
   the same context. Splitting into separate calls would lose that shared view.
3. Send to `gemini-2.5-flash` with a system instruction that pins the exact
   three-section markdown structure, and print the response.

### Engineering notes

- **Prompt-injection hardening.** Each article is wrapped in a fence tagged with
  a random per-run nonce (`secrets.token_hex(8)`), and the system instruction
  tells the model to treat anything inside a fence as data only. The fence tags
  are also stripped from incoming filenames and text so a hostile article cannot
  forge or close a fence. This blunts "ignore your instructions" payloads hidden
  in article bodies.
- **Fail fast.** The tool checks `GEMINI_API_KEY` up front and exits with a clear
  message instead of failing deep inside the SDK.
- **Deliberately minimal.** No retries, no argparse, no logging. For a one-shot
  CLI a plain crash is more informative than a silent retry, and the output
  quality lives almost entirely in the prompt.

## Assumptions

- Articles are plain text files (no web scraping) on the same topic and in English.
- Combined article length fits in the model context window.

See [`REPORT.md`](REPORT.md) for design rationale and sample output, and
[`AI_USAGE.md`](AI_USAGE.md) for how AI tooling was used to build it.

## License

Coursework project for NJIT CS485. No formal license is attached.
