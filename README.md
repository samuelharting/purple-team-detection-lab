# Purple-Team Detection Validation Lab

An isolated Windows lab used to validate ATT&CK-mapped telemetry and custom detections with Sysmon 15.21 and Wazuh 4.14.6.

## Verified project evidence

- six controlled ATT&CK-mapped tests
- telemetry captured for all six tests
- all five expected detections triggered
- custom rules and orchestration authored for the lab
- isolated VM environment with no production or customer data

## Validation workflow

```mermaid
flowchart LR
  T["Controlled ATT&CK-mapped tests"] --> W["Windows VM"]
  W --> S["Sysmon telemetry"]
  S --> Z["Wazuh ingestion and custom rules"]
  Z --> V["Detection result and evidence review"]
```

## Scope and safety

This repository is a sanitized evidence summary. It does not include credentials, private infrastructure, customer data, unsafe payloads, or instructions for targeting external systems.

## Representative detection logic

The `examples/representative-detection.yml` file documents the structure of a safe, non-production test rule. It is illustrative and is not presented as the exact Wazuh deployment configuration.
