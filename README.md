# dammgo forge — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`dammgo-forge/.github`) serves as the administrative and identity root for the **dammgo forge** organization on GitHub ([github.com/dammgo-forge](https://github.com/dammgo-forge)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/dammgo-forge](https://github.com/dammgo-forge).
- **`README.md`** *(this file)*: The technical repository documentation for engineers, auditors, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
dammgo-forge/.github (local: dammgo-forge-github-profile/)
├── profile/
│   ├── assets/
│   │   └── logo.svg          # Vector organization wordmark (forge-amber #F97316 accent)
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (dammgo-forge)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Clinical Sobriety:** Public surfaces follow the *Engineering Longevity* standard—clean, structured Markdown without badge clutter or transient marketing copy.
- **Native Dark/Light Compatibility:** Content is authored in plain Markdown first (and vector-first SVGs when visual assets are introduced) so it renders cleanly across all GitHub themes.
- **Deliberate Surface Exposure:** Internal foundry systems remain private by default; public surfaces expose only institutional identity and hardened artifacts ready for release.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "dammgo-forge-github-profile"`, `domain_type: "project"`, with `requires_parent: "dammgo-forge"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*Engineered by **dammgo forge** — Engineering Longevity.*
