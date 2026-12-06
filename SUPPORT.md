# Support

apt-6 is maintained by a small team, in the open, without funding. Support is
best effort and there is no paid tier.

## Where to go

| You want to | Go to |
| --- | --- |
| Report a bug or a broken listing | the repository's **bug report** issue form |
| Ask how something works | the repository's **Discussions** tab |
| Request a feature | the repository's **feature request** form |
| Report a vulnerability | [private security advisory](https://github.com/apt-6/.github/security/advisories/new) — never a public issue |
| Report a security listing in ATLAS | `atlas` issue with the `report` label |
| Report someone breaking the code of conduct | see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

## Before you open an issue

- Read the project README; the browser tools and CLIs behave differently on
  purpose and most "why does X not work like Y" questions are answered there.
- For the CLIs, include the exact command, the exit code and your Python
  version. `linkclean --explain` and `masklog scan --stats` tell us most of what
  we need.
- For a redaction bug, send the *shape* of the input, not the real secret.

## What we cannot help with

- Recovering data after a redaction was written to disk. Redaction is one-way
  by design; keep the original if you may need it.
- Judging whether a specific link is safe. PHISHLENS reports structural signals
  with no reputation data and no page fetch; it is one input, not a verdict.
- Removing a third-party project from ATLAS because you disagree with it. Use
  the report issue if a listing is dead, hijacked or unsafe.
- Takedown of links you shared with a tracking parameter. `linkclean` removes
  them before they leave your machine; that is the supported workflow.

## Response times

Realistically: days, not hours. Security reports are triaged first — see
[SECURITY.md](SECURITY.md) for the targets we commit to.