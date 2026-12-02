# Mayank Sekhar

**Principal AI Security Engineer. 12 years securing AWS estates, now contributing upstream to runtime detection, software supply chain integrity and AI agent security.**

[thinkwerke.com](https://thinkwerke.com) · [GitHub](https://github.com/mayanksekhar) · [GitLab](https://gitlab.com/mayanksekhar)

Status as of 2 December 2026.

## Focus

* **Runtime detection:** rules that catch real attacker behaviour without drowning defenders in false positives.
* **Software supply chain:** hardened, minimal and verifiable container images.
* **AI agent security:** guardrails and test probes for agents that can run commands and fetch URLs.

A recurring attack path ties much of this together: an agent or workload steered into requesting a cloud instance metadata endpoint, which hands out credentials. I work on detecting it, blocking it and testing for it.

## Merged

### Falco rules: fix false positives in a stable rule ([#374](https://github.com/falcosecurity/rules/pull/374))
Falco is a CNCF graduated runtime security project.

* **Problem:** a stable detection rule produced false positives on modern systemd hosts. An earlier fix had stalled because the process that triggers the alert reports its name as a bare number at runtime, so no name based exception could ever match it.
* **Change:** rewrote the exception to match on the resolved binary path instead of the process name, a signal a process cannot change by how it names itself. Also found a second, related case the original report had missed.
* **Verification:** a deterministic before and after test on identical recorded activity. The false positive disappears and genuine threats are still detected.
* **Outcome:** reviewed and merged by the Falco maintainers, shipping in Falco 0.45.0.

### Falco prempti: WebFetch guardrails for AI coding agents ([#60](https://github.com/falcosecurity/prempti/pull/60), closes [#49](https://github.com/falcosecurity/prempti/issues/49))
Prempti is a Falco powered policy layer for AI coding agents.

* **Problem:** the default ruleset covered shell commands but had no rule for the WebFetch tool, so an agent steered to a cloud metadata endpoint or a known malware hosting domain went unflagged.
* **Change:** added a `tool.input_url` field filled from the fetch URL only, so prompt text can never trigger a rule. Added a deny rule for cloud metadata endpoints, including the decimal, hex and octal encodings of the metadata IP, and an ask rule for known indicator of compromise hosting domains. Matching is anchored to the URL host, so a path, query or userinfo that merely mentions a listed host does not match.
* **Review:** maintainer review caught a regex flag that Falco's POSIX regex engine rejects and a port pattern that let `host:password@` userinfo pass as the destination. Both fixed, with tests for each.
* **Verification:** unit tests for the field extractor and end to end tests against the shipped rules, covering deny, ask, and benign lookalike URLs. The full suite passes with Falco 0.44.0 and all 8 CI checks passed.
* **Outcome:** approved and merged by the maintainers.

## In progress

| Project | Item | What and why | Status |
|---|---|---|---|
| Docker Hardened Images | [#302](https://github.com/docker-hardened-images/catalog/issues/302), PRs [#462](https://github.com/docker-hardened-images/catalog/pull/462), [#463](https://github.com/docker-hardened-images/catalog/pull/463), [#464](https://github.com/docker-hardened-images/catalog/pull/464) | Hardened images for the Kyverno policy reporter plugins. A Kyverno maintainer confirmed the PRs look good and that the images should become the chart defaults. Definitions are pinned to the newest versions the catalog's Go 1.26 toolchain can build. | Open. Follow up chart PR committed once these merge |
| Docker Hardened Images | [#732](https://github.com/docker-hardened-images/catalog/issues/732) | Requested hardened images for the Falco ecosystem, which had no catalog coverage. | Awaiting maintainer |
| Chainguard malcontent | [#1813](https://github.com/chainguard-dev/malcontent/issues/1813) | Proposed detection rules for cloud metadata endpoints beyond the existing AWS and GCP rules (Azure, Oracle Cloud, Alibaba Cloud, DigitalOcean), each endpoint and required header checked against provider documentation first. | Awaiting maintainer |
| NVIDIA garak | [#2502](https://github.com/NVIDIA/garak/issues/2502) | Proposed a probe and detector for agents steered into requesting cloud metadata endpoints. Confirmed the gap by searching the codebase and separated it from related SVG and XXE proposals and the generic agent_breaker probe. | Awaiting maintainer |

## Analysis and review

* **[dhi-vs-melange-kyverno-plugin](https://github.com/mayanksekhar/dhi-vs-melange-kyverno-plugin):** compares a Docker Hardened Images definition with a melange and apko build of the same plugin. Scanning the built binaries gives 13 HIGH or CRITICAL findings for version 0.6.1 against 1 for 0.7.3, and the write up documents the toolchain gap that keeps the latest plugin versions out of the catalog.
* **NVIDIA garak [#1779](https://github.com/NVIDIA/garak/pull/1779), context compliance probe:** found and reproduced robustness bugs in the generated variant using a stub attacker model. Valid JSON that is not an object crashes the probe, null values are accepted, single line fenced replies are dropped, and total generation failure is silent. The path also had no tests.
* **NVIDIA garak [#1849](https://github.com/NVIDIA/garak/pull/1849), data structure injection probe:** answered the maintainer's request for reproducible testing with offline control runs and a live run against a small open model (10 of 30 prompts flagged), then inspected every flagged output by hand. Showed with a short script that the detector matches the trigger anywhere in the JSON, so a mention inside a note field counts as an attack success.

## What I'm working on

I want AI agents and cloud workloads to be safe by default, and I try to get there by fixing gaps upstream where many teams benefit, then building on top of that work.

**Building**
* **Thinkwerke AI:** an AI threat modelling agent that maps a codebase against MITRE ATLAS and the OWASP LLM Top 10. The plan is to run it on open source projects and publish the resulting reports.
* **Detection as code:** Sigma and KQL detections paired with graph based attack path analysis in Neo4j, so a detection can be judged by the path it protects and not just by a single event.
* **Hardened images:** distroless Java images and hardened Kyverno plugin images, tracked in the Docker Hardened Images catalog work above.

**Researching**
* **Non human identity risk in agentic systems:** an identity risk engine and a research paper with working artifacts, aligned with the OWASP NHI and Agentic Top 10 work.
* **SBOM and VEX quality:** an empirical study of how accurate real world SBOMs and VEX statements are, motivated by the practical problems of EU Cyber Resilience Act compliance.

**Direction**
* Move from single rules to coverage: for each class of agent attack path, a detection, a guardrail and a test probe.
* Keep contributing upstream first. When a gap exists in a project the community already uses, I fix it there before building anything of my own.
