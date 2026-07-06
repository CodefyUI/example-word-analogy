# example-word-analogy

A word-analogy service you can publish as a real HTTP API, built with
[CodefyUI](https://docs.codefyui.com/). It computes
`vector(positive_a) - vector(negative) + vector(positive_b)` in the fully
offline `demo-16d` word-vector space (59 hand-crafted words, 16 dimensions,
ships with CodefyUI -- no downloads, no external services), then asks
`CosineSimilarity` which vocabulary words are nearest to that analogy vector.
The canonical call is king - man + woman, and the answer is queen.

- Inputs (all strings, all optional, default `king` / `man` / `woman`):
  - `positive_a` -- word A of the analogy A - B + C
  - `negative` -- word B, subtracted from A
  - `positive_b` -- word C, added to A - B
- Outputs:
  - `nearest` -- the top-5 nearest vocabulary words, best first
  - `similarity` -- a `[1, 59]` tensor of cosine scores, aligned with the
    alphabetical demo-16d vocabulary

This repo is a CodefyUI **project directory**: a self-contained git repo where
the graph files themselves are the storage (see
https://docs.codefyui.com/usage/project-directories for the full model).

## Prerequisites

Requires CodefyUI (`cdui`) installed -- see
https://docs.codefyui.com/getting-started/installation.

## Quick start

```
git clone https://github.com/CodefyUI/example-word-analogy
cd example-word-analogy
cdui start --project .
```

Open the editor at the printed URL, load the `word-analogy` graph, and press
Run. Canvas runs use each GraphInput's `default` param, so nothing else is
needed. Expected result on the `nearest` output:

```
[["queen", "duchess", "princess", "mother", "goddess"]]
```

queen first. The canvas reads left to right: three GraphInputs feed three
WordVector lookups, two Add nodes compose A - B + C (the first has
`alpha = -1` to subtract), and CosineSimilarity compares the result against a
fourth WordVector holding the entire vocabulary.

## Publish it as an HTTP API

Commit any changes first, then publish the graph and record git provenance:

```bash
git add -A && git commit -m "your change"
cdui project publish . --graph word-analogy --slug word-analogy
```

### Mint an API key

The session token lives at `<user_data_dir>/codefyui/session.token` -- on
Windows `%LOCALAPPDATA%\codefyui\session.token`, on macOS `~/Library/Application
Support/codefyui/session.token`, on Linux `~/.local/share/codefyui/session.token`.

PowerShell:

```powershell
$TOKEN = Get-Content "$env:LOCALAPPDATA\codefyui\session.token"
'{"name": "my-first-key"}' | Set-Content -Encoding ascii key.json
curl.exe -X POST -H "X-CodefyUI-Token: $TOKEN" -H "Content-Type: application/json" --data "@key.json" http://127.0.0.1:8000/api/keys
```

bash:

```bash
TOKEN=$(cat ~/.local/share/codefyui/session.token)
printf '%s' '{"name": "my-first-key"}' > key.json
curl -X POST -H "X-CodefyUI-Token: $TOKEN" -H "Content-Type: application/json" --data "@key.json" http://127.0.0.1:8000/api/keys
```

The response contains the full token exactly once:
`{"id": 1, "name": "my-first-key", "prefix": "cdui_...", "token": "cdui_..."}`.
Windows note: in PowerShell, `curl` is an alias for `Invoke-WebRequest`; always
type `curl.exe`.

### Call your API

Write `payload.json`:

```json
{"inputs": {"positive_a": "king", "negative": "man", "positive_b": "woman"}, "timeout_s": 60}
```

PowerShell:

```powershell
curl.exe -X POST -H "Authorization: Bearer cdui_YOUR_KEY_HERE" -H "Content-Type: application/json" --data "@payload.json" http://127.0.0.1:8000/api/apps/word-analogy/invoke
```

bash:

```bash
curl -X POST -H "Authorization: Bearer cdui_YOUR_KEY_HERE" -H "Content-Type: application/json" --data "@payload.json" http://127.0.0.1:8000/api/apps/word-analogy/invoke
```

Sample response (excerpt of a real run):

```json
{
  "status": "ok",
  "run_id": "ac1006aeaf444b87b88133cd3b86c2af",
  "app": "word-analogy",
  "version": 1,
  "device": "cpu",
  "outputs": {
    "nearest": [["queen", "duchess", "princess", "mother", "goddess"]],
    "similarity": {"__type__": "tensor", "shape": [1, 59], "dtype": "torch.float32", "values": [[0.0, 0.0, "... 59 cosine scores ..."]]}
  },
  "error": null,
  "timing": {"total_s": 0.0}
}
```

Since all three inputs are optional, `{"inputs": {}}` also works and returns
the king/man/woman defaults. Try other analogies from the same vocabulary, for
example duke - man + woman:

```json
{"inputs": {"positive_a": "duke", "negative": "man", "positive_b": "woman"}, "timeout_s": 60}
```

returns `"nearest": [["duchess", "queen", "princess", "mother", "sister"]]`.

### See your runs

```bash
curl -s -H "X-CodefyUI-Token: $TOKEN" http://127.0.0.1:8000/api/apps/word-analogy/runs
```

Each row has `run_id`, `version`, `status`, `device`, `total_s`, and which API
key called it. Fetch one run for the recorded inputs, outputs, and per-node
timings at `.../runs/RUN_ID_HERE`. The machine-readable contract lives at
`GET /api/apps/word-analogy/openapi.json`.

## Notes

- Fully offline: the demo-16d vectors are built into CodefyUI. No model
  downloads, no API keys to third parties, works air-gapped.
- Vocabulary: only the 59 words listed in the `wv_vocab` node's `words` param
  are known. Out-of-vocabulary input words are dropped (`keep_oov = false`),
  which can make the result empty -- stick to the vocabulary.
- `exclude_self_words` on the CosineSimilarity node statically removes
  `king,man,woman` (the defaults) from the top-k so the answer is not the
  question. It is a static param: for other analogies the input words may
  appear in `nearest` alongside the answer. If they bother you, add your words
  to that param.
- How to modify: raise `top_k` for a longer answer list, set the GraphInput
  `required` flags to true to force callers to always send words, or replace
  the two Add nodes with any other tensor arithmetic to serve a different
  vector composition.

## Continuous integration

```
cdui project validate .
```

runs the same publish pre-flight checks CI should gate on (secrets, contract,
entry points, wiring, node validity). See
https://docs.codefyui.com/usage/project-directories for the full project
directory model (the `graphs/` + `layout/` split, `.env` handling, plugin
pinning, and publish provenance).
