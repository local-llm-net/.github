# Adding a result to the compatibility matrix

The [compatibility matrix](README.md) records which models run on which hardware and how fast.
For new tests, choose a local-llm.net project from the [gaps list](README.md#most-wanted-gaps).
Adding a row is the easiest first pull request in the
organisation: one JSON object, no build, no tests to write.

There are two ways to contribute a result. Either is fine, and failures are as useful as successes.

## 1. Open a test report

Run a model with any of the projects, then open a **Test report** issue on that project's
repository (New issue → Test report) and fill in the form. A maintainer, or you, then turns it
into a row, citing the issue as the source.

clowd has its own issue templates, so for clowd use option 2, or describe your run in a
regular issue.

## 2. Add the row yourself

1. Fork [local-llm-net/.github](https://github.com/local-llm-net/.github) and create a branch,
   for example `compat/mullama-llama32-3b-m3`.
2. Open [`compat/matrix.json`](matrix.json) and add an object to the end of `entries`. Copy an
   existing entry and change the values. Every key is described in [schema.md](schema.md):

   ```json
   {
     "project": "mullama",
     "version": "v0.5.1",
     "model": "Llama-3.2-3B-Instruct",
     "quant": "Q4_K_M",
     "os": "macOS 15.2",
     "cpu": "Apple M3 Pro",
     "gpu": "Apple M3 Pro (Metal)",
     "ram": "36 GB",
     "result": "works",
     "tok_s": 41.5,
     "source": "https://github.com/local-llm-net/mullama/issues/123",
     "date": "2026-12-16",
     "notes": null
   }
   ```

3. `source` must be a link to public evidence. Usually that's a Test report issue you opened
   (option 1). If you'd rather not open an issue, open your pull request first and use its URL.
4. Check the file (Python 3.11 or newer, nothing to install):

   ```bash
   python3 scripts/render_compat.py
   ```

   This validates `matrix.json` and regenerates `compat/README.md`. Commit the regenerated
   README too if you like. If you don't, it is rebuilt automatically when your pull request
   is merged.
5. Open a pull request titled like `compat: mullama + Llama-3.2-3B on M3 Pro`. The
   **Compatibility matrix** check validates the data.

## Tips for a useful result

- Say exactly what you ran: release tag or commit, the model file name, and the command.
- `tok_s` is generation speed for a single request. Most projects print it (`-v`, the footer
  of a chat UI, or a benchmark command). If you only have a total time, leave it `null`.
- Not sure whether it's `works-with-workarounds`? If you had to do anything the README doesn't
  tell you to, it is. Put the workaround in `notes`, and consider opening an issue for it too.
- Don't include names, usernames or email addresses in the data.
