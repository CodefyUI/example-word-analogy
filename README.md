# example-word-analogy

example-word-analogy is a small [CodefyUI](https://docs.codefyui.com/) service that solves word analogies of the form `A - B + C` (the classic case is `king - man + woman = queen`) using a hand-crafted, fully offline 16-dimensional word-vector space that ships built into CodefyUI -- no model downloads, no network calls, no API keys. It is a CodefyUI **project directory**: a self-contained git repository holding the graph itself, its canvas layout, project-scoped assets, and an env template, all as plain files you can read, diff, and review. Clone this repo and you have the entire service -- run it locally with the CodefyUI CLI, or publish it as a versioned HTTP API on your own machine.

## How it works

| Node | Role in this service |
| --- | --- |
| `start-1` (Start) | Entry point. Its `trigger` output fires `in_positive_a`, `in_negative`, `in_positive_b`, and `wv_vocab`. |
| `in_positive_a` (GraphInput) | Declares API input `positive_a`: string, optional, default `"king"`. Word A of `A - B + C`. |
| `in_negative` (GraphInput) | Declares API input `negative`: string, optional, default `"man"`. Word B, subtracted from A. |
| `in_positive_b` (GraphInput) | Declares API input `positive_b`: string, optional, default `"woman"`. Word C, added to `A - B`. |
| `wv_a` (WordVector) | Looks up the `demo-16d` embedding for `in_positive_a`'s value, via its wired `tokens` input (its own static `words` param is unused while that wire is connected). |
| `wv_b` (WordVector) | Same wiring as `wv_a`, but for `in_negative`'s value. |
| `wv_c` (WordVector) | Same wiring as `wv_a`, but for `in_positive_b`'s value. |
| `wv_vocab` (WordVector) | Has no `tokens` wire, so it embeds its own static `words` param instead: the full 59-word `demo-16d` vocabulary. Outputs those embeddings plus their labels as the comparison set. |
| `sub_b` (Add, `alpha = -1.0`) | `wv_a.embeddings + (-1.0) * wv_b.embeddings` -- computes `positive_a - negative`. |
| `add_c` (Add, `alpha = 1.0`) | `sub_b.tensor + 1.0 * wv_c.embeddings` -- adds `positive_b`, producing the final analogy vector. |
| `similarity` (CosineSimilarity, `top_k=5`, `exclude_self_words="king,man,woman"`) | Cosine-compares the analogy vector to all 59 vocabulary embeddings, ranks them, and hides king/man/woman from the ranking. |
| `out_nearest` (GraphOutput) | Publishes `similarity`'s `top_k_labels` as the API output `nearest`. |
| `out_similarity` (GraphOutput) | Publishes `similarity`'s `similarity` tensor as the API output `similarity`. |

Start fans out over four trigger edges: one each to the three `GraphInput` nodes and one to `wv_vocab`, so all four begin the run together. Each `GraphInput`'s `value` output feeds the `tokens` input of its own `WordVector` node, which turns that single word into a 16-dimensional vector. The two `Add` nodes chain together to compose `positive_a - negative + positive_b` into one vector, and `similarity` scores that vector against every vocabulary embedding, returning the top 5 labels and the full similarity row through the two `GraphOutput` nodes.

## Quick start

You need CodefyUI (`cdui`) installed -- see https://docs.codefyui.com/getting-started/installation if you don't have it yet.

```bash
git clone https://github.com/CodefyUI/example-word-analogy
cd example-word-analogy
cdui start --project .
```

`cdui start --project .` starts the server against this project directory and prints the project's path, a short git commit SHA, and a URL to open. Open that URL, load the `word-analogy` graph from the toolbar's graph list, then press Run. Canvas runs use each `GraphInput`'s `default` value, so you don't have to type anything. You should see this on the `nearest` output:

```json
[["queen", "duchess", "princess", "mother", "goddess"]]
```

queen first -- `exclude_self_words` on the `similarity` node keeps king/man/woman themselves out of the ranking.

## API

### Inputs

| Name | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `positive_a` | string | No | `king` | Word A of the analogy A - B + C (e.g. king). |
| `negative` | string | No | `man` | Word B, subtracted from A (e.g. man). |
| `positive_b` | string | No | `woman` | Word C, added to A - B (e.g. woman). |

### Outputs

| Name | Description |
| --- | --- |
| `nearest` | Top-k nearest vocabulary words to A - B + C, best first (one list per query). |
| `similarity` | Cosine similarity of the analogy vector to every vocabulary word, aligned with the alphabetical demo-16d vocabulary. |

All three inputs are optional, so `{"inputs": {}}` is a valid call and returns the king/man/woman defaults. The request body may also carry an optional `timeout_s` (seconds).

Request body for `POST /api/apps/word-analogy/invoke`:

```json
{"inputs": {"positive_a": "king", "negative": "man", "positive_b": "woman"}}
```

Response (a real run):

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

Other analogies from the same vocabulary work too, e.g. `duke - man + woman`: `{"inputs": {"positive_a": "duke", "negative": "man", "positive_b": "woman"}}` returns `"nearest": [["duchess", "queen", "princess", "mother", "sister"]]`.

## Publish it as a real API

With the server from Quick start still running on this project, turn it into a versioned HTTP API. URLs below use `http://127.0.0.1:8000` as a placeholder -- use the port your `cdui start` printed. Windows note: in PowerShell, `curl` is an alias for `Invoke-WebRequest`; always type `curl.exe`.

**1. Validate.** Runs the full publish pre-flight on every graph (the secret-in-graph check, contract, entry points, wiring, node/preset validity) and errors if `.env` is tracked by git -- this is the CI gate. This graph already wires Start's trigger to every `GraphInput` and to `wv_vocab`, so it should pass unchanged:

```bash
cdui project validate .
```

**2. Commit.** Publish records `git rev-parse HEAD` and `git status --porcelain` on every version and warns loudly (without blocking) if the tree is dirty, so commit first:

```bash
git add -A
git commit -m "your change"
```

**3. Publish.** `codefyui.project.toml` sets no default `[publish]` target in this repo, so `--graph` and `--slug` are required every time. This wraps `POST /api/apps/{slug}/publish` with a project-mode guard confirming this project is the one the running server has open:

```bash
cdui project publish . --graph word-analogy --slug word-analogy
```

**4. Mint an API key.** The session token lives at `%LOCALAPPDATA%\codefyui\session.token` (Windows), `~/Library/Application Support/codefyui/session.token` (macOS), or `~/.local/share/codefyui/session.token` (Linux).

PowerShell:
```powershell
# payload.json: {"name": "demo"}
$token = Get-Content "$env:LOCALAPPDATA\codefyui\session.token"
curl.exe -s -X POST "http://127.0.0.1:8000/api/keys" `
  -H "X-CodefyUI-Token: $token" -H "Content-Type: application/json" `
  --data "@payload.json"
```
bash:
```bash
TOKEN=$(cat ~/.local/share/codefyui/session.token)   # macOS: ~/Library/Application Support/codefyui/session.token
curl -s -X POST http://127.0.0.1:8000/api/keys \
  -H "X-CodefyUI-Token: $TOKEN" -H "Content-Type: application/json" \
  --data '{"name": "demo"}'
```

`# -> {"id": 1, "name": "demo", "prefix": "cdui_xxxxxxxx", "token": "cdui_..."}` -- the full key is shown ONCE, in the `token` field. Save it somewhere safe.

**5. Invoke it** (replace `cdui_YOUR_KEY` with that token):

PowerShell:
```powershell
# payload.json: {"inputs": {"positive_a": "king", "negative": "man", "positive_b": "woman"}}
curl.exe -s -X POST "http://127.0.0.1:8000/api/apps/word-analogy/invoke" `
  -H "Authorization: Bearer cdui_YOUR_KEY" -H "Content-Type: application/json" `
  --data "@payload.json"
```
bash:
```bash
curl -s -X POST http://127.0.0.1:8000/api/apps/word-analogy/invoke \
  -H "Authorization: Bearer cdui_YOUR_KEY" -H "Content-Type: application/json" \
  --data '{"inputs": {"positive_a": "king", "negative": "man", "positive_b": "woman"}}'
```

**6. See what ran.** Every resolved invoke writes one row to SQLite: newest-first metadata at `.../runs`, or a full row (inputs, outputs, per-node timings) at `.../runs/{run_id}`. Both accept the API key or the session token:

```bash
curl -s http://127.0.0.1:8000/api/apps/word-analogy/runs \
  -H "X-CodefyUI-Token: $TOKEN"
```

**7. Confirm which commit is live:**

PowerShell:
```powershell
curl.exe -s "http://127.0.0.1:8000/api/apps/word-analogy/versions" -H "X-CodefyUI-Token: $token"
```
bash:
```bash
curl -s http://127.0.0.1:8000/api/apps/word-analogy/versions \
  -H "X-CodefyUI-Token: $TOKEN"
```

Each entry carries `git_commit`, `git_dirty`, and `active`. The active version's `GET /api/apps/word-analogy/openapi.json` carries the same commit under `x-codefyui-git-commit` / `x-codefyui-git-dirty` in its `info` block -- both the versions list and the machine-readable contract trace back to the exact commit you published from.

## Project anatomy

```
graphs/word-analogy.graph.json     logic: nodes, edges, params (positionless, reviewable diffs)
layout/word-analogy.layout.json    canvas positions for the same graph (generated, low-noise diffs)
assets/images/  assets/models/  assets/data/    project-confined data root (empty here -- this graph reads no files)
.env.example                       committed template of required secret keys
.env                                your secrets -- gitignored, never committed
codefyui.project.toml               manifest: project name, plugin pins, default publish target
```

This repo pins no plugins (every node here -- `Start`, `GraphInput`, `GraphOutput`, `WordVector`, `Add`, `CosineSimilarity` -- ships built into CodefyUI) and sets no default `[publish]` target, which is why publish above spells out `--graph`/`--slug` explicitly. `.env.example`'s generic `OPENAI_API_KEY`/`ANTHROPIC_API_KEY` lines are CodefyUI's standard project scaffold -- this graph has no LLM or network node, so none of them are needed; `.env` can stay empty or absent.

For the full model behind this split -- why positions and logic live apart, how validate/publish/restore work, and what a project directory scaffolds -- see https://docs.codefyui.com/usage/project-directories.

## Make it yours

- **Change the vocabulary.** `wv_vocab`'s `words` param is one space-separated string (currently the 59 words listed above). Removing or reordering words there changes the comparison set. That same 59-word list is also the *entire* vocabulary the `demo-16d` backend knows, so a word you add must already have a hand-crafted vector in CodefyUI itself -- it can't invent a vector for a brand-new word offline.
- **Change how many results come back, or which words get hidden.** `top_k` on `similarity` (default `5`) sets the length of `nearest`; `exclude_self_words` (default `king,man,woman`) is a comma-separated, case-insensitive list of labels to drop from the ranking -- update it to match different canonical inputs, or clear it to let input words reappear.
- **Change the arithmetic.** `sub_b` and `add_c` are both plain `Add` nodes (`tensor = tensor_a + alpha * tensor_b`). Change either `alpha`, rewire which tensors feed them, or add more `Add` nodes to compose vectors differently -- e.g. drop `sub_b` and wire `wv_a` straight into `add_c` to just add two words instead of running a full analogy.

After any change, re-run `cdui project validate .`, commit, and publish a new version with `cdui project publish . --graph word-analogy --slug word-analogy`.

## Requirements and troubleshooting

- **Fully offline, no GPU needed.** The `demo-16d` vectors ship inside CodefyUI itself -- no model downloads, no calls to any external service, no API keys. The response's `device` field reflects whatever device CodefyUI runs on (`cpu` by default); this graph is too small to benefit from a GPU.
- **Unrecognized words vanish silently.** Every `WordVector` node has `keep_oov: false`, so a word outside the vocabulary is dropped rather than erroring, which can leave `nearest` empty with no explanation. The 59-word `wv_vocab` list (see How it works) is `demo-16d`'s entire vocabulary, not just a curated comparison set -- so it also doubles as the full list of legal input words. Matching is case-insensitive (`King` == `king`).
- **One word per input.** `WordVector` tokenizes on whitespace and commas, so a value like `"king queen"` looks up two vectors instead of one and changes the shape of the composed query and of `nearest`. Keep each input to a single word.
- **`normalize: false` on every `WordVector` node is intentional and harmless.** `CosineSimilarity` always L2-normalizes its `queries` and `keys` internally before scoring, so results are true cosine similarity either way.
- **`exclude_self_words` is a static list, not automatic.** It always hides `king,man,woman`; if you call the API with different words, those words can still appear in `nearest` unless you also update `exclude_self_words` (see Make it yours).
