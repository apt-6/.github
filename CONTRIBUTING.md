# Contributing to apt-6

Thanks for taking the time. This repository holds the defaults every project
under [apt-6](https://github.com/apt-6) inherits. A project with its own
`CONTRIBUTING.md` (currently `atlas`, `linkclean` and `masklog`) overrides the
parts that differ; everything below still applies.

## Before you start

- Search [issues](https://github.com/apt-6) and discussions for the same idea.
- For anything larger than a typo or a one-line fix, open an issue first. It is
  cheaper for both of us than a rejected pull request.
- Security problems never go in an issue — see [SECURITY.md](SECURITY.md).

## Projects and their checks

Everything here is meant to be verifiable on a plain machine with Python 3.9+
and Node 18+. No build step, no bundler, no framework.

| Repository | What it is | Run before you push |
| --- | --- | --- |
| `phishlens` | in-browser URL threat inspector | `node tests/core.test.js` and `python3 scripts/check_site.py` |
| `atlas` | searchable OSINT resource index | `node tests/core.test.js` and `python3 scripts/check_site.py` |
| `tools` | four browser utilities on one page | `node tests/core.test.js` and `python3 scripts/check_site.py` |
| `linkclean` | CLI: strip tracking, redact secrets | `python3 -m unittest discover -s tests -v` |
| `masklog` | CLI: mask secrets and PII in logs | `python3 -m unittest discover -s tests -v` |

The browser projects also ship a `make check`-style path; read the project
README for its exact target. `check_site.py` is not decorative — it fails the
build when a client file gains `fetch`, `XMLHttpRequest`, `localStorage`,
`document.cookie` or a third-party URL.

## Rules that are not up for negotiation

These are the product, not preferences. A pull request that breaks one is not
merged, however good the feature is.

1. **No network from browser tools.** After the page loads it must not talk to
   anything. No analytics, no CDN, no fonts, no error reporting.
2. **No storage of user input.** Not in `localStorage`, not in cookies, not in
   the URL.
3. **Zero runtime dependencies in the CLIs.** Standard library only. A new
   dependency needs a written justification in the issue.
4. **No generative or stock artwork.** Logos, icons and social cards are drawn
   from explicit coordinates in `scripts/make_brand.py` / `make_icons.py`.
5. **No real data in issues, tests or examples.** Redact it. Use addresses from
   RFC 2606 and the documentation ranges in RFC 5737.
6. **Tests come with behaviour.** A bug fix gets a regression test; a detector
   change gets a positive and a negative case.

## Making a change

```bash
# 1. work on a branch, never on main
git switch -c fix/short-description

# 2. keep the diff to one topic; run the project's checks
# 3. commit in the imperative mood, present tense
git commit -m "masklog: skip binary files during directory scans"

# 4. open the pull request against main and fill in the template
```

Small details that keep review quick:

- Prefix the subject with the project name when the change is not obvious from
  the file list.
- Explain *why* in the body. The diff already shows *what*.
- If you changed behaviour, say what a user will notice.
- If you could not run a check, say so instead of claiming it passed.

## Review

A maintainer reads every pull request. Expect comments about scope, tests and
the six rules above rather than style. There is no formatter to argue with:
match the file you are editing.

First-time contributors may see CI wait for approval before it runs. That is a
GitHub default for new accounts, not a judgement about your patch.

## Licence

By opening a pull request you agree that your contribution is licensed under
the project's MIT licence.