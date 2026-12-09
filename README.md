> **Moved.** This guard is now `assay` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# assay

**Uploads accepted by real content type, not a claimed one — the disguised-file bypass proven blocked both ways in CI.**

Decide a file is a safe image from its *extension* or the client-sent
`Content-Type`, and an attacker uploads a script renamed `photo.png` — the server
stores and later serves active content. `assay` sniffs the actual bytes (magic
number) and accepts only an allowlist of real types. It shows the disguised file
**passing** the declared-type check, then shows content sniffing rejecting it —
on every push, against the real `filetype` detector.

```
validate_declared_unsafe("image/png", allowed)   ─► True for HTML named .png   → BYPASS (the risk)
validate_content_safe(HTML bytes, allowed)         ─► False (sniffed not image)  → REJECTED
validate_content_safe(real PNG / JPEG, allowed)    ─► True                        → OK
validate_content_safe(real GIF, allowed)           ─► False (image, not allowed)  → allowlist enforced
sniff_mime(PNG bytes)                               ─► image/png (any filename)    → content wins
```

## How it works

[`assay.py`](assay.py):

- **`sniff_mime(content)`** — reads the leading magic bytes with `filetype` and
  returns the real MIME type (or `None` if unrecognised).
- **`validate_content_safe(content, allowed)`** — accepts only when the sniffed
  type is on the allowlist. A disguised file sniffs as HTML/unknown and is
  rejected; a real but non-allowlisted type (e.g. GIF when only PNG/JPEG are
  allowed) is also rejected.
- **`validate_declared_unsafe`** — trusts the client's declared type, included
  only to demonstrate the bypass in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_upload.sh
```

Expected tail:

```
 assay upload type validation: 8 passed, 0 failed
```

## Layout

```
assay.py            sniff_mime + validate_content_safe (allowlist) + validate_declared_unsafe (the demo)
tests/test_assay.py the two-way proof (disguise demonstrated, then rejected; real images pass; content beats filename)
tests/run_upload.sh runs it in a pinned Python image
.github/workflows/  CI: the upload-type proof + shellcheck
```

## Limits (what this does and does not prove)

- **Type sniffing is necessary, not sufficient.** Also store uploads outside the
  web root (or on a separate domain), serve them with a fixed
  `Content-Type` and `Content-Disposition: attachment` plus
  `X-Content-Type-Options: nosniff` (see the companion `lintel` repo), and never
  execute the upload directory.
- **Magic-byte checks can be fooled by polyglots.** A file can be a valid image
  *and* valid script (GIFAR-style). For formats that matter, re-encode/transcode
  the file (e.g. decode and re-emit the image) so only clean output is stored.
- **Allowlist the types, and cap the size.** Only accept the specific types you
  need, and bound the upload size (pair with a decompression/size guard — see
  the companion `ration` repo) to avoid resource abuse.
- **`validate_declared_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
