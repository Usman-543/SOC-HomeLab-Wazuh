# Lab architecture

```mermaid
flowchart LR
  subgraph VB[VirtualBox lab]
    W[Windows 11 endpoint: Wazuh agent and Sysmon] -->|Endpoint telemetry| M[Ubuntu 24.04: Wazuh Manager]
    M -->|Alerts and indexed records| I[Wazuh Indexer]
    I -->|Search and visualizations| D[Wazuh Dashboard]
  end
  A[SOC analyst] -->|Review and triage| D
```

The Windows endpoint supplies security events and file integrity signals; the manager decodes and evaluates them, the indexer stores alert data, and the dashboard supports analyst investigations. Vulnerability inventory and security configuration assessment are also visible in the dashboard. This logical diagram follows the existing lab description; network mode and exact runtime settings still need independent validation.
