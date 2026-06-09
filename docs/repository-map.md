---
layout: page
title: Repository Map
---

# Repository Map

`constitutional_runtime` is a public documentation, essay, diagram, evidence, and whitepaper repository. It is not the private implementation source tree.

```text
.
├── README.md
├── README.en.md
├── README.zh-CN.md
├── LICENSE
├── LICENSE-CODE
├── CITATION.cff
├── .github/
├── assets/
│   └── social-preview/
├── docs/
├── chapter1/
│   ├── README.md
│   ├── README.zh-CN.md
│   ├── final-draft-v3/
│   │   ├── package-v3/
│   │   ├── package-v3-en/
│   │   ├── github-pages.md
│   │   └── en/
│   └── references/
├── chapter2/
│   ├── README.md
│   ├── README.zh-CN.md
│   └── final-draft-v7.3/
│       ├── package-v7.3/
│       └── github-pages.md
└── .internal/
```

## Public Entries

- Root READMEs provide language selection, current thesis, reading order, license, and citation.
- `chapter1/` and `chapter2/` hold published chapter packages and version maps.
- `docs/` holds reader-facing orientation pages.
- `assets/` holds public visual assets such as the social preview image.
- `.github/` holds issue templates, PR template, CODEOWNERS, and Actions workflows.

## Private Boundary

`.internal/` remains private-by-design authoring and release-support material. Public pages should not link into it. If internal material becomes public, publish a sanitized public copy instead of exposing the internal path.
