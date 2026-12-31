# SourcedFigures Verify

Informational only. Not investment, legal or tax advice.

## Install

This is the Cline `llms-install.md` for this public examples repository.
No production origin is recorded here. Replace `{origin}` when one exists.
Do not submit a directory listing from this file.

- Transport: streamable HTTP
- URL: `{origin}/mcp`
- Signup: `POST {origin}/signup` with a JSON body of two fields, `email` and
  `terms_version`
- Terms: read them at `{origin}/terms` before you sign up. Sending
  `terms_version` accepts them.
- Current terms version: get the `terms_version` value to send from
  `{origin}/llms.txt`
- Header on `tools/call`: `Authorization: Bearer <key>`
- `initialize` and `tools/list` need no key

## Snippets

- `examples/python/check_fact.py`
- `examples/javascript/check_fact.mjs`

Both read `VERIFY_BASE_URL`, `VERIFY_API_KEY`, and `VERIFY_FACTS_FILE`
(default `examples/verify-facts.json`). Each exits non-zero if a fact does not match.
Get the key from `POST {origin}/signup`, which issues a Free tier key.

## Action

`examples/verify-facts` is a composite action named `verify facts` that runs
the Python snippet. Pass it `base_url`, `api_key`, and `facts_file`.

```yaml
uses: florida-charter/ap100700-sourcedfigures-verify-examples-template/examples/verify-facts@main
```
