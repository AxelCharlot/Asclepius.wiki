# Roadmap

| Version | Content | Status |
|---|---|---|
| 0.1.0 | Base: API, web UI, account, health probes, Docker image, CI. | Done |
| 0.2.0 | Log collection from the Docker API and live log viewer. | Done |
| 0.3.0 | Incident detection with rules, incident pages and Discord alerts. | Done |
| 0.4.0 | Incident analysis with the local LLM, and a chat for each incident. | Done |
| 0.5.0 | Remediation (restart, start, stop) after approval, with an audit trail. | Planned |
| 1.0.0 | Deployment on the homelab host, with its Ansible role. | Planned |
| Later | Fine-tuning of the model with the verdicts of the user. | Idea |

## 0.5.0 — Remediation

- You approve or reject the proposed action.
- Only a container with the label `asclepius.remediate=true` can receive an action.
- Asclepius writes each action in an audit trail and sends the result to Discord.

## 1.0.0 — Deployment

- An Ansible role in the Homelab repository deploys Asclepius, its two socket proxies (read only, and actions) and `llama.cpp`.
- Nginx Proxy Manager publishes `asclepius.home`.
