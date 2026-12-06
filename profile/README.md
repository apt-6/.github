<div align="center">

<img src="https://raw.githubusercontent.com/apt-6/tools/main/docs/assets/icon-512.png" alt="Onionvuln-Ai" width="120" height="120">

# Onionvuln-Ai

**Original, defensive tooling for people who handle sensitive data.**

[![GitHub](https://img.shields.io/badge/GitHub-apt--6-181717?logo=github)](https://github.com/apt-6)
[![Browser tools](https://img.shields.io/badge/try-browser%20tools-54e3a1?logo=githubpages&logoColor=060b1c)](https://apt-6.github.io/tools/)
[![ATLAS directory](https://img.shields.io/badge/browse-ATLAS%20directory-d9a441?logo=readthedocs&logoColor=0a0b0d)](https://apt-6.github.io/atlas/)
[![PHISHLENS](https://img.shields.io/badge/inspect-PHISHLENS-e0654a?logo=googlelens&logoColor=0a0908)](https://apt-6.github.io/phishlens/)

[![license: MIT](https://img.shields.io/badge/license-MIT-d9a441)](https://github.com/apt-6/phishlens/blob/main/LICENSE)
[![telemetry: none](https://img.shields.io/badge/telemetry-none-54e3a1)](https://github.com/apt-6/.github/blob/main/SECURITY.md)
[![runtime deps: 0](https://img.shields.io/badge/CLI%20runtime%20deps-0-54e3a1)](https://github.com/apt-6/masklog)

</div>

## Start here

Pick the situation, not the product. Every browser tool runs entirely on the
page you already have open: nothing is installed, nothing is uploaded, and the
page still works offline after the first load.

| If you are about to... | Open |
| --- | --- |
| paste a log into a ticket or a chat | [**masklog**](https://apt-6.github.io/tools/#masklog) — masks secrets and PII first |
| share a link someone sent you | [**linkclean**](https://apt-6.github.io/tools/#linkclean) — drops tracking parameters and tokens |
| decide whether a link is a phishing attempt | [**PHISHLENS**](https://apt-6.github.io/phishlens/) — explains every structural red flag |
| find a tool you half remember | [**ATLAS**](https://apt-6.github.io/atlas/) — 6,700+ searchable resources |

```bash
# if you live in a terminal: clone once, install locally (no PyPI package yet)
git clone https://github.com/apt-6/masklog   && pip install ./masklog    # mask secrets and PII in logs
git clone https://github.com/apt-6/linkclean && pip install ./linkclean  # strip tracking and secrets from URLs
```

## Live sites

Everything is static, hosted on GitHub Pages and runs with no install, no account
and no backend.

| Site | Link | What it is |
| --- | --- | --- |
| **Browser toolbox** | https://apt-6.github.io/tools/ | Four privacy tools that run in the browser. |
| **PHISHLENS** | https://apt-6.github.io/phishlens/ | URL threat inspector for phishing triage. |
| **ATLAS** | https://apt-6.github.io/atlas/ | Searchable directory of security research resources. |

---

## Browser toolbox

**https://apt-6.github.io/tools/**

Four privacy tools run entirely in the browser. Nothing is uploaded, stored or
tracked, and the page works offline after the first load.

| Tool | What it does |
| --- | --- |
| [**masklog**](https://apt-6.github.io/tools/#masklog) | Detects and masks secrets and PII in pasted logs. |
| [**linkclean**](https://apt-6.github.io/tools/#linkclean) | Removes tracking parameters and redacts secrets in URLs. |
| [**jsonfmt**](https://apt-6.github.io/tools/#jsonfmt) | Formats, validates and minifies JSON locally. |
| [**passgen**](https://apt-6.github.io/tools/#passgen) | Generates strong passwords with a secure random source. |

Same logic is available on the command line in [masklog](https://github.com/apt-6/masklog)
and [linkclean](https://github.com/apt-6/linkclean).

## PHISHLENS

**https://apt-6.github.io/phishlens/**

Reads a URL the way a machine does: it splits the address into its real parts,
decodes lookalike hosts and explains every phishing signal with a 0–100 score.

- **Anatomy view** of scheme, userinfo, host, registrable domain, port, path and query.
- **Lookalike decoding** for homoglyphs, punycode, mixed alphabets and invisible characters.
- **Explainable signals** for brand impersonation, typosquats, IP/numeric hosts, shorteners,
  high-abuse TLDs, executable downloads and redirect parameters.
- **Batch mode** for a list of URLs, with CSV and JSON export.
- **Private by design** — it never fetches the URL you paste, never stores input and makes
  no network requests.

Start with something deliberately wrong, such as
`https://paypal.com.secure-login.example/verify?token=1`, and read the breakdown
underneath the score.

## ATLAS

**https://apt-6.github.io/atlas/**

A searchable index of OSINT, threat-intelligence, dark-web monitoring and privacy
resources, with a reviewed submission flow.

- Search by title, host, description, category or type.
- Filter by category, type or `.onion` host; every filtered view is a shareable deep link.
- Copy any URL with one click; all outbound links are `nofollow noopener`.
- Submit a link from the site: it is validated and de-duplicated (scheme, trailing slash and
  tracking parameters are ignored) before a maintainer reviews it.
- Mobile-first and offline-capable, with a PWA manifest.

## What we build

Open, defensive security tooling that helps people handle sensitive data without
leaking it. Everything here is original work, built with responsible disclosure in
mind — no scraped personal data, no leaked records, no exploitation tooling.

## Repositories

| Repository | What it does | Stack |
| --- | --- | --- |
| [**tools**](https://github.com/apt-6/tools) | Browser toolbox hosted on GitHub Pages — redact, clean, format, generate | JavaScript |
| [**phishlens**](https://github.com/apt-6/phishlens) | In-browser URL threat inspector with explainable phishing signals | JavaScript |
| [**atlas**](https://github.com/apt-6/atlas) | Curated, searchable directory of security research resources | JavaScript, Python |
| [**masklog**](https://github.com/apt-6/masklog) | Detects and masks secrets and PII in files and logs before you share them | Python |
| [**linkclean**](https://github.com/apt-6/linkclean) | Strips tracking parameters and redacts secrets from URLs before you share them | Python |

## Principles

- **Local-first** — tools run in your browser or on your machine; your data does not leave it.
- **Defensive** — we build detection and protection, not exploitation.
- **Original** — original code and research only; never published personal data.
- **Responsible** — security issues are reported privately and fixed in the open.

## Get involved

- Read [CONTRIBUTING.md](https://github.com/apt-6/.github/blob/main/CONTRIBUTING.md).
  Every project states its exact test command, and none of them needs a build step.
- Found a vulnerability? Follow [SECURITY.md](https://github.com/apt-6/.github/blob/main/SECURITY.md)
  — private reporting, never a public issue.
- Not sure where something belongs? [SUPPORT.md](https://github.com/apt-6/.github/blob/main/SUPPORT.md)
  says what we can and cannot help with.
- Add a resource to ATLAS or report a bad one from the site itself; the form
  opens a prefilled issue that CI validates before a maintainer sees it.

## If this is useful

Starring a repository is the only signal that tells other people the tool is
worth their time. If one of these saved you a paste, a scramble or a leaked key:

[**★ star phishlens**](https://github.com/apt-6/phishlens) ·
[**★ star atlas**](https://github.com/apt-6/atlas) ·
[**★ star tools**](https://github.com/apt-6/tools) ·
[**★ star masklog**](https://github.com/apt-6/masklog) ·
[**★ star linkclean**](https://github.com/apt-6/linkclean)

---

<sub>Built and maintained by the Onionvuln-Ai team.</sub>