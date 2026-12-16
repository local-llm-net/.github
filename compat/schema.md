# Compatibility matrix schema

The data is [matrix.json](matrix.json). [README.md](README.md) is generated from it by
[`scripts/render_compat.py`](../scripts/render_compat.py); do not edit the README by hand.

JSON is used (not YAML) so the renderer needs nothing beyond the Python standard library.

## Top level

| Key | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Always `1` for now. |
| `projects` | array | The projects that get a section, in display order. Each has `name`, `repo`, `summary`, and optionally `test_report_form` (`false` if the repo has its own issue templates, so the org-wide Test report form is not offered there) and `gaps` (`false` to leave a project that cannot run models yet out of the gaps list, with a `gaps_reason`). |
| `popular_models` | array | Models listed under "Most-wanted gaps". Each has a display `name` and a `match` list. A project counts as covered when any of its entries' `model`, lowercased with everything but letters and digits removed, contains a `match` string (also written that way, e.g. `qwen2505b` for Qwen2.5-0.5B). |
| `entries` | array | One object per result, described below. |

## Entry

One entry is one person (or one CI run, or one benchmark write-up) running one model with one
project on one machine.

| Key | Required | Type | Meaning | Example |
|---|---|---|---|---|
| `project` | yes | string | One of the `projects[].name` values. | `"mullama"` |
| `version` | yes | string | Release tag, or the commit you built (short SHA is fine). | `"v0.5.1"`, `"b5057e7855d4"` |
| `model` | yes | string | Model name as published, with size and variant. | `"Qwen2.5-0.5B-Instruct"` |
| `quant` | no | string or null | Quantisation or weight format. | `"Q4_K_M"`, `"BF16"` |
| `os` | no | string or null | Operating system and version. | `"Ubuntu 24.04"`, `"macOS 15.2"` |
| `cpu` | one of cpu/gpu | string or null | CPU model. | `"Apple M3 Pro"` |
| `gpu` | one of cpu/gpu | string or null | GPU model, plus driver/CUDA/Metal if relevant. Leave `null` for CPU-only runs. | `"NVIDIA RTX 4090, CUDA 12.4"` |
| `ram` | no | string or null | System RAM (and VRAM if useful). | `"32 GB"` |
| `result` | yes | string | `works`, `works-with-workarounds` or `fails`. | `"works"` |
| `tok_s` | no | number or null | Generation (decode) speed in tokens per second, single stream unless `notes` says otherwise. Leave `null` if you didn't measure it. | `28.4` |
| `source` | yes | string | A `https://github.com/` link to the evidence: a Test report issue, a pull request, or a permalink (a `blob/<commit>/` URL) to a benchmark or doc. | `"https://github.com/local-llm-net/mullama/issues/123"` |
| `date` | yes | string | Date the result was measured (or, for docs, last updated), `YYYY-MM-DD`. | `"2026-12-16"` |
| `notes` | no | string or null | Workarounds, flags used, what failed, batch size if not 1. One or two sentences. | `"Needed --flash-attn off."` |

No other keys are allowed. `null` and a missing optional key mean the same thing: "not recorded".

### What the results mean

- **works**: runs as documented and the output is correct (coherent text, matching a reference where one exists).
- **works-with-workarounds**: runs, but only after something not in the docs (a flag, an env var, a patch, a manual step). Say what in `notes`.
- **fails**: does not load, crashes, or produces wrong or degenerate output. Say what happened in `notes`.

### Rules

- Every entry needs evidence anyone can open. Do not add results that are not written down somewhere public.
- No personal data. Link the issue; don't copy names, usernames or email addresses into the data.
- One machine and one model per entry. Rerunning a newer version is a new entry, not an edit, so history is kept.
