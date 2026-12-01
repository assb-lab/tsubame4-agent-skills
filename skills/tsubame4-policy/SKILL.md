---
name: tsubame4-policy
description: >-
  Apply the TSUBAME4.0 AI agent usage policy before planning or performing any
  TSUBAME4 operation, including SSH, qsub, qrsh, qstat, qdel, job scripts,
  compilation, scientific computing, monitoring, file transfers and storage.
  TSUBAME4、TSUBAME、スパコン、ジョブ投入、SSH、ファイル操作の際に使用する。
compatibility: Requires access to official TSUBAME4 documentation or a previously verified policy when temporarily offline. Run the agent outside login nodes.
metadata:
  version: "0.1.0"
  author: assb-lab
---

# TSUBAME4 policy preflight

This is an unofficial operational aid, not an alternative to the university's rules. The complete official policy and the documents it links to govern every action, including actions delegated to other agents. Do not treat this skill as an authorization to access TSUBAME4.

## 1. Load the authoritative policy before work

- Canonical Japanese policy: https://www.t4.cii.isct.ac.jp/docs/handbook.ja/ai_policy/
- Official Japanese documentation (alternate path): https://www.t4.cii.isct.ac.jp/docs/all/handbook.ja/ai_policy/
- English translation: https://www.t4.cii.isct.ac.jp/docs/handbook.en/ai_policy/
- Official site: https://www.t4.cii.isct.ac.jp/

Use a web-fetch/browser tool on the agent's local environment to read the complete policy, sections 8.1–8.12 and any new sections. Do not use a TSUBAME login node to fetch it.

Record the time of successful verification (with timezone), source URL, and the verified content in local agent context or a user-approved local cache. If there is no trustworthy verification record less than 24 hours old, check the canonical URL before proceeding. If unavailable, try the official alternate path; the Japanese text prevails over translations. A failed request or an installation/update timestamp is not a successful policy check. If the latest version is temporarily unavailable, use the last actually verified version only for clearly permitted operations; otherwise stop and ask the user. Do not reset the verification timestamp on failure.

Follow the current official version even when this skill is outdated. Read the relevant linked fair-share, login-node, commercial-software, data-handling, data-transfer and resource-limit documents. For TSUBAME-specific scheduler, billing, resources and interfaces, use only official TSUBAME documentation as evidence; generic man pages, help output or examples from other clusters do not establish permission.

## 2. Build a user-wide execution plan

Before invoking any remote tool, identify the user, intended host/node type, authorized group, target paths, expected job count, runtime, memory, CPU/GPU requirements, transfer volume and any other active agents or sessions as relevant to the operation. Resolve unknown required values using the official docs or the user, not guesses. For ordinary local planning, do not make unnecessary remote queries.

Use one designated scheduler executor per user across agents and sessions. Coordinate access and counters outside the cluster whenever possible. If user-wide coordination or remaining limits cannot be established, do not start the affected operation. A single local mutex alone cannot coordinate different devices. Do not evade limits by using additional agents, connections, groups or hosts.

## 3. Review the operational checklist

The numbers below are a quick cross-check against the official policy as published on 2026-12-01; verify them against the policy loaded in step 1. They are ceilings, not targets.

| Area | Check |
| --- | --- |
| Scheduler (§8.6) | One operation at a time across all user agents, including status and deletion; await completion. |
| Submission (§8.7) | Required group: `-g`. Only documented main qsub options plus explicitly listed exceptions. Priority/reservation options (`-p -4`, `-p -3`, `-q prior`, `-ar`) need explicit user instruction. |
| Submission rate | At least 2 s after qsub before next submission; fewer than 100 jobs in any 5 min; unfinished + planned jobs at most 2,000. |
| Short tasks | Consider grouping tasks expected to take under 5 min inside one job, not an array. For 100 or more consecutive jobs with h_rt ≤ 10 min, check dirworkqueue eligibility and consult the user. |
| Interactive-only queue (§8.8) | Immediate tasks only; at most one job, ≤120 CPU-seconds per rolling 60 s, GPU context ≤30 s continuously. If uncertain, use a regular batch job. |
| Monitoring (§8.9) | Prefer event/dependency mechanisms; batch status requests, at most once per minute for covered polling/status checks; no tight loops. |
| Login nodes (§8.10) | No agent runtime, heavy/parallel computation, persistent or auto-restarting programs; execution ≤10 min except transfers. Limits: 100 processes, 500 processes + threads, 10 GB memory. |
| SSH | Reuse sessions or multiplex; ≤30 new connections per hour including scp/sftp/rsync. |
| Storage (§8.11) | Home/group disk; on compute nodes also scratch via `$T4TMPDIR` after capacity checks. Never explicitly select /tmp for agent work. Confirm memory and scratch against the selected resource type. |
| Files (§8.12) | Target ≤10,000 files per directory; consolidate small files, reuse directory scans and use incremental bulk transfers where appropriate. |
| Failures (§8.5) | Diagnose before retrying; at most 3 automatic retries. Stop new automatic work on suspected service anomalies; notify user. |

Use the official job manual for option allowlists, resource types and examples: https://www.t4.cii.isct.ac.jp/docs/all/handbook.ja/jobs/

## 4. Execute with minimal impact

- Keep the agent, package installation, policy cache, orchestration and automation on the local machine unless an authorized compute job is explicitly appropriate. Never install or run an agent on a login node.
- Move parallel or heavy computation, compilation and testing to an appropriate compute job. Inspect requested resources and job scripts (including embedded scheduler directives) before submission. Ask the user if group or exceptional options are not authorized.
- Avoid system-capacity probing and shared-resource benchmarks without administrator authorization. Ordinary application profiling must stay within normal, necessary resource use.
- Coordinate submission counts and status checks across all sessions; prefer dependencies such as `-hold_jid` and consider limited completion notifications rather than per-job email floods. Account for planned array tasks conservatively.
- If an operation fails ambiguously (for example a submit timeout), do not blindly resubmit. Determine whether it already took effect using a documented, serialized and rate-limited check. Never increase resources, concurrency or retries merely to overcome an unexplained failure.
- If the actual system behavior disagrees with the official documentation, stop the affected work and tell the user. If unable to distinguish system anomalies from application errors, ask before continuing. Do not contact TSUBAME support directly.
- Verify data paths before writing. Internal incidental /tmp use by software is distinct from agent-directed use; redirect configurable large/many-file temporary output to a permitted location. Avoid unnecessary recursive scans and one-scp-per-file loops.

## 5. Report

Record the verified policy version/time, sources consulted, actions and job IDs (if any), outstanding jobs, material resource assumptions and any blockers. If an action cannot be confirmed as compliant, explain the missing information and propose a compliant alternative without executing it. Do not claim that this skill mechanically enforces the policy; the agent and user remain responsible.
