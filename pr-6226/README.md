# SigmaHQ Contribution — PR #6226

## Improve the description of `Sysmon File Executable Creation Detected`

| Field | Detail |
|---|---|
| Upstream repository | [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) |
| Pull request | [#6226 — docs: improve description of `Sysmon File Executable Creation Detected`](https://github.com/SigmaHQ/sigma/pull/6226) |
| Status | **Merged** on 3 September 2026 |
| Rule | [`rules/windows/sysmon/sysmon_file_executable_detected.yml`](https://github.com/SigmaHQ/sigma/blob/master/rules/windows/sysmon/sysmon_file_executable_detected.yml) |
| Rule ID | `693a44e9-7f26-4cb6-b787-214867672d3a` |
| Type | Documentation / false-positive guidance improvement |
| Related earlier attempt | [PR #6210](https://github.com/SigmaHQ/sigma/pull/6210) (closed, superseded by #6226) |

## Summary

This contribution started from a practical false-positive observation: legitimate remote-support software (SimpleHelp) writing an executable to a monitored path triggered the Sigma rule `Sysmon File Executable Creation Detected`.

My first proposal was to document SimpleHelp specifically as a known false-positive source. During review, the SigmaHQ maintainers reframed the problem more generally and more correctly: the rule fires on **any** Portable Executable (PE) file created in a path monitored by the local Sysmon configuration, so the specific product is not the root cause. If legitimate software generates excessive hits, the Sysmon configuration is monitoring paths that are too broad and should be narrowed.

The merged change therefore rewrote the rule description and its false-positive guidance to explain:

- what the detection catches and why it is valuable;
- that alert volume depends entirely on the paths monitored by the Sysmon configuration;
- that noise from legitimate software usually indicates an overly permissive Sysmon configuration;
- that the correct tuning action is to narrow the monitored paths, rather than suppressing the detection.

## Background: the detection

Sysmon Event ID 29, `FileExecutableDetected`, is generated when an executable file is created in a location covered by the Sysmon configuration. The Sigma rule intentionally matches every such event:

```yaml
logsource:
    product: windows
    service: sysmon
detection:
    selection:
        EventID: 29
    condition: selection
level: medium
```

There is no product, path or signer filter in the rule itself. Its precision comes from the Sysmon configuration deployed on the endpoint: monitor sensitive or unusual locations and the signal is strong; monitor broad, busy directories and legitimate installers and updaters will generate noise.

That design makes the rule a good example of a detection whose quality depends on telemetry configuration as much as on the rule logic.

## What changed

Only one file was modified: `rules/windows/sysmon/sysmon_file_executable_detected.yml` (+6 / −2 lines).

### Description

Before, the description simply restated the trigger condition. The merged version explains the detection value and the tuning responsibility:

> Detects Portable Executable (PE) files creation events logged by Sysmon in paths monitored by the used Sysmon configuration. This is a high-value detection for catching unauthorized or suspicious executable drops. Alert volume and scope depend entirely on which paths or files are monitored in the Sysmon config. A high noise level or hits from known-legitimate software are a strong signal that the Sysmon configuration is too permissive, not that the detection itself is wrong and probably needs to be tuned to a more restrictive set of paths or files.

### False positives

Before:

```yaml
falsepositives:
    - Unlikely
```

After:

```yaml
falsepositives:
    - Legitimate software writing executables to monitored paths - if this occurs, narrow the Sysmon configuration to more sensitive paths rather than suppressing this rule
```

The detection logic itself was not changed. This was a deliberate choice: adding a SimpleHelp-specific exclusion would have hidden one symptom while leaving the underlying configuration problem in place, and could have created a blind spot if the same paths or product were abused.

## How the contribution evolved

| Date | Step |
|---|---|
| 7 August 2026 | Opened [PR #6210](https://github.com/SigmaHQ/sigma/pull/6210), proposing a false-positive fix for SimpleHelp remote support. |
| 11 August 2026 | PR #6210 closed without merging. |
| 13 August 2026 | Opened [PR #6226](https://github.com/SigmaHQ/sigma/pull/6226) with a revised approach based on maintainer feedback: document the false-positive behaviour instead of filtering the product. |
| 14 August 2026 | Maintainer review approved the direction and refined the final wording, generalising the guidance from one product to Sysmon configuration tuning. |
| 3 September 2026 | PR #6226 merged into SigmaHQ/sigma. |

## Attribution and collaboration

I identified the false-positive scenario, opened the original and revised pull requests, and iterated on the proposal. The final description wording was refined by SigmaHQ maintainers during review, in particular to generalise the guidance beyond SimpleHelp. The merged result is therefore a collaborative improvement, which is exactly how the SigmaHQ review process is supposed to work.

## What I learned

1. **A false positive is a symptom, not always the root cause.** The triggering product was legitimate, but the real issue was the scope of the monitored paths.
2. **Product-specific exclusions can create blind spots.** Remote-support tools are also abused by attackers, so excluding one by name deserves extra scrutiny.
3. **Telemetry configuration is part of detection engineering.** A correct rule can still be noisy if the underlying Sysmon configuration collects too broadly.
4. **Good documentation is operational guidance.** Analysts need to know not only what fired, but what to do next: here, narrow the Sysmon configuration instead of suppressing the rule.
5. **Maintainer feedback improves contributions.** The merged version is more general and more useful than my first proposal.

## Interview summary

> I contributed to SigmaHQ after observing a false positive involving legitimate remote-support software and the Sysmon FileExecutableDetected rule. My first idea was to document that product as a known false-positive source, but maintainer review showed the deeper issue: the rule fires on any executable created in monitored paths, so repeated legitimate hits mean the Sysmon configuration is too permissive. The merged pull request rewrote the rule description and false-positive guidance to explain that tuning principle instead of adding a product-specific exclusion.

## Links

- Merged pull request: https://github.com/SigmaHQ/sigma/pull/6226
- Earlier closed attempt: https://github.com/SigmaHQ/sigma/pull/6210
- Current rule upstream: https://github.com/SigmaHQ/sigma/blob/master/rules/windows/sysmon/sysmon_file_executable_detected.yml
- SigmaHQ: https://sigmahq.io/
