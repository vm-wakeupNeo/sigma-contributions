# Sigma Contributions

Documentation of my contributions to [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma), the main Sigma detection rule repository.

Each contribution has its own folder, named after the upstream pull request number, with a detailed write-up: the problem, the technical context, what changed, maintainer feedback, and what I learned. Every folder links directly to the original pull request so the contribution can be verified upstream.

## Contributions

| Pull request | Contribution | Status | Write-up |
|---|---|---|---|
| [#6226](https://github.com/SigmaHQ/sigma/pull/6226) | Improve the description and false-positive guidance of `Sysmon File Executable Creation Detected` | Merged, 3 September 2026 | [pr-6226](pr-6226/) |

## How this repository is organized

```text
sigma-contributions/
├── README.md        <- this index
└── pr-6226/
    └── README.md    <- detailed documentation of the contribution
```

New contributions will be added as new `pr-<number>/` folders, following the same structure:

- summary and links to the upstream pull request and rule;
- background and technical context;
- what changed and why;
- review feedback and how the proposal evolved;
- lessons learned.

## About Sigma

Sigma is a generic signature format for SIEM systems. Rules written in Sigma can be converted to the query languages of many security platforms, which makes SigmaHQ/sigma a shared, community-maintained detection knowledge base used by detection engineers and SOC teams worldwide.
