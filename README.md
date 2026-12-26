# sigma-contributions

## Description

This repository documents my contributions to [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma), the main Sigma detection rule repository.

Sigma is a generic signature format for SIEM systems: rules written in Sigma can be converted to the query languages of many security platforms, which makes SigmaHQ/sigma a shared, community-maintained detection knowledge base used by detection engineers and SOC teams worldwide.

## How the contributions are organized

Each contribution has its own folder, named after the number of the upstream pull request.

Inside every folder there is a detailed write-up of the contribution, covering:

- the problem that started it;
- the technical context behind the rule involved;
- what was changed and why;
- the feedback received during review and how the proposal evolved;
- what I learned from the process.

Every write-up also links directly to the original pull request and to the rule upstream, so each contribution can be verified at the source.

## Why document them here

A merged pull request shows the final change, but not the reasoning behind it: the false positive that triggered it, the first approach that did not work, or the maintainer feedback that improved it.

This repository keeps that full story in one place, contribution by contribution, as a record of my growth in detection engineering.
