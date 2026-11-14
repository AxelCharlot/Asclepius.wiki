# Asclepius

Asclepius is a self-healing agent for a Docker homelab.

Asclepius has two main jobs:

1. **Find and explain incidents.** Asclepius reads the logs of all the containers on a host. Rules find the errors. A local LLM explains each incident and gives the probable cause.
2. **Propose and apply a fix.** The LLM proposes a recommendation and, if possible, an action: restart, start or stop a container. You approve the action in the web UI, and then Asclepius does it.

Asclepius sends an alert to a Discord webhook for each new incident and for each result of an action.

All the data stays in the homelab. Asclepius uses only a local LLM. It never sends logs to an external service, except the Discord alerts.

## Status

Version 0.5.0 applies an approved action (restart, start or stop) on a container, checks the result, and keeps an audit trail. Version 0.4.0 explains each incident with a local LLM (`Qwen3.5-4B` in `llama.cpp`), has a chat for each incident, and keeps your verdicts for a later fine-tuning. Version 0.3.0 finds the incidents with rules, keeps their log context, and sends Discord alerts. Version 0.2.0 collects the logs of all the containers and shows them live in the web UI. Version 0.1.0 has the base of the project: the web UI with the account, the API, the Docker image and the CI. The [Roadmap](Roadmap) shows the next versions.

## Pages

- [Architecture](Architecture): the parts of Asclepius and how they work together.
- [Configuration](Configuration): the environment variables.
- [Docker setup](Docker-setup): how to run Asclepius.
- [Development](Development): how to change and test the code.
- [Releases](Releases): how a version goes from a tag to the homelab.
- [Roadmap](Roadmap): the plan, version by version.

## Why "Asclepius"

Asclepius is the Greek god of medicine. His rod, a staff with one snake, is the logo of the project.
