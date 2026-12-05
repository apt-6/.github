<div align="center">

<img src="https://raw.githubusercontent.com/apt-6/tools/main/docs/assets/icon-512.png" alt="Onionvuln-Ai" width="120" height="120">

# Onionvuln-Ai

**Original, defensive tooling for people who handle sensitive data.**

[![GitHub](https://img.shields.io/badge/GitHub-apt--6-181717?logo=github)](https://github.com/apt-6)
[![Browser tools](https://img.shields.io/badge/try-browser%20tools-54e3a1?logo=githubpages&logoColor=060b1c)](https://apt-6.github.io/tools/)
[![ATLAS directory](https://img.shields.io/badge/browse-ATLAS%20directory-d9a441?logo=readthedocs&logoColor=0a0b0d)](https://apt-6.github.io/atlas/)

</div>

## Use the tools now — no install

Four privacy tools run entirely in your browser on GitHub Pages. Nothing is
uploaded, stored or tracked.

### ▶ https://apt-6.github.io/tools/

| Tool | What it does |
| --- | --- |
| [**masklog**](https://apt-6.github.io/tools/#masklog) | Detects and masks secrets and PII in pasted logs. |
| [**linkclean**](https://apt-6.github.io/tools/#linkclean) | Removes tracking parameters and redacts secrets in URLs. |
| [**jsonfmt**](https://apt-6.github.io/tools/#jsonfmt) | Formats, validates and minifies JSON locally. |
| [**passgen**](https://apt-6.github.io/tools/#passgen) | Generates strong passwords with a secure random source. |

## Inspect a suspicious link

**[PHISHLENS](https://apt-6.github.io/phishlens/)** reads a URL the way a machine
does: it splits the address into its real parts, decodes lookalike hosts
(homoglyphs, punycode, mixed alphabets) and explains every phishing signal with
a 0–100 risk score. Batch mode checks a list and exports CSV or JSON. It never
fetches the URL you paste, so nothing is uploaded and the destination is never
contacted.

## Browse the directory

**[ATLAS](https://apt-6.github.io/atlas/)** is a searchable index of OSINT,
threat-intelligence, dark-web monitoring and privacy resources. Ten categories,
sixteen resource types, duplicate-free, with a reviewed submission flow.

- Search by title, host, description, category or type.
- Filter by category, type or `.onion` host; deep-link any filtered view.
- Submit a link from the site — it is validated and de-duplicated before review.

## What we build

Open, defensive security tooling that helps people handle sensitive data without
leaking it. Everything here is original work, built with responsible disclosure in
mind — no scraped personal data, no leaked records, no exploitation tooling.

## Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**atlas**](https://github.com/apt-6/atlas) | Curated, searchable directory of security research resources | JavaScript, Python |
| [**phishlens**](https://github.com/apt-6/phishlens) | In-browser URL threat inspector with explainable phishing signals | JavaScript |
| [**tools**](https://github.com/apt-6/tools) | Browser toolbox hosted on GitHub Pages — redact, clean, format, generate | JavaScript |
| [**masklog**](https://github.com/apt-6/masklog) | Detects and masks secrets and PII in files and logs before you share them | Python |
| [**linkclean**](https://github.com/apt-6/linkclean) | Strips tracking parameters and redacts secrets from URLs before you share them | Python |

## Principles

- **Local-first** — tools run in your browser or on your machine; your data does not leave it.
- **Defensive** — we build detection and protection, not exploitation.
- **Original** — original code and research only; never published personal data.
- **Responsible** — security issues are reported privately and fixed in the open.

## Get involved

- Read a project's `CONTRIBUTING.md` and open an issue.
- Found a vulnerability? Follow the project's `SECURITY.md` — please do not open a
  public issue with sensitive details.

---

<sub>Built and maintained by the Onionvuln-Ai team.</sub>
