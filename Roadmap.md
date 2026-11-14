# Roadmap

| Version | Content | Status |
|---|---|---|
| 0.1.0 | Base: API, web UI, account, health probes, Docker image, CI. | Done |
| 0.2.0 | Log collection from the Docker API and live log viewer. | Done |
| 0.3.0 | Incident detection with rules, incident pages and Discord alerts. | Planned |
| 0.4.0 | Incident analysis with the local LLM, and a chat for each incident. | Planned |
| 0.5.0 | Remediation (restart, start, stop) after approval, with an audit trail. | Planned |
| 1.0.0 | Deployment on the homelab host, with its Ansible role. | Planned |
| Later | Fine-tuning of the model with the verdicts of the user. | Idea |

## 0.3.0 — Incident detection

- Rules find the errors: error levels, tracebacks, exit codes other than 0, OOM kills, unhealthy containers and restart loops.
- Asclepius groups the lines of one error into one incident, and keeps the lines before and after it.
- A Discord webhook receives an alert for each new incident.
- The Docker `die` event with an exit code other than 0 starts an incident at once.
- The settings page changes the rules, the webhook and the list of ignored containers.

## 0.4.0 — LLM analysis

- `llama.cpp` serves a small open model on the homelab host.
- The LLM gives a summary, the probable cause, the evidence, the recommendations and, if possible, one action.
- Asclepius removes secrets from the log lines before it sends them to the LLM.
- You can ask questions about an incident in a chat.
- You can mark an analysis as useful or wrong. These verdicts make a data set for a later fine-tuning.

## 0.5.0 — Remediation

- You approve or reject the proposed action.
- Only a container with the label `asclepius.remediate=true` can receive an action.
- Asclepius writes each action in an audit trail and sends the result to Discord.

## 1.0.0 — Deployment

- An Ansible role in the Homelab repository deploys Asclepius, its two socket proxies (read only, and actions) and `llama.cpp`.
- Nginx Proxy Manager publishes `asclepius.home`.
