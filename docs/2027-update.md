# 2027 update: AI-assisted incident response, with humans in command

This update extends the kit for 2027 practice. The templates stay the same in structure: [severity model](../templates/severity.md), [incident channel checklist](../templates/incident_channel.md), [status update](../templates/status_update.md), [timeline log](../templates/timeline.md), [postmortem](../templates/postmortem.md), and [on-call expectations](ONCALL.md). What changes is that AI copilots and agents now sit inside the incident channel. Used well, they cut the clerical load on the scribe and the comms lead. Used carelessly, they invent facts during the worst possible hour. The sections below define the safe operating pattern.

## 1. Copilots for timeline building and log summarization

The incident channel checklist already assigns a human scribe to the timeline. In 2027 the scribe works with a copilot instead of typing everything by hand:

- **Automatic timeline drafts.** The copilot ingests alert timestamps, deploy events, chat messages, and status page changes, then drafts entries in the [timeline log](../templates/timeline.md) format (UTC, event, source). Every draft entry keeps its source link. The scribe approves, corrects, or deletes entries; nothing lands in the official timeline unreviewed.
- **Log and metric summarization.** The copilot summarizes the last N minutes of logs and the key dashboard movements into a short brief for the Incident Commander: what changed, when, and which services are involved. Summaries must quote or link the underlying log lines and panels. A summary without sources is treated as a rumor.
- **Change correlation.** The copilot cross-references the incident start time against the change calendar (already linked in the channel checklist) and flags candidate changes. Flagging is all it does; declaring a cause is a human decision.
- **Status update drafts.** The copilot drafts stakeholder updates in the [status update](../templates/status_update.md) format from approved timeline entries. The comms lead edits and sends. Drafts never go to customers or executives directly from the copilot.

Action: add a "Copilot" line to the incident channel checklist next to the scribe role: scribe owns the timeline, copilot drafts, scribe approves.

## 2. Agents gather context. Humans execute remediation.

The hard rule for 2027: **agents are read-only during incidents.**

- **What agents may do without approval:** query dashboards and logs, fetch runbooks, list recent deploys and config changes, check dependency health, and assemble a context pack for the IC (current impact estimate, related alerts, last known good state, relevant runbook links).
- **What agents may never do:** restart services, roll back deploys, change configuration, scale resources, modify feature flags, or run any command that changes system state. There is no severity level at which this relaxes. SEV-1 time pressure is exactly when an unreviewed automated action does the most damage.
- **The approval pattern.** If an agent proposes a remediation step, it presents it as a written proposal: command or action, expected effect, rollback path. A named human approves it in the channel, and a human (or a pre-existing, separately approved automation, not the incident agent) executes it. The proposal and the approval both go into the timeline.
- **Pre-approved automation is different.** Existing runbook automation that your team reviewed, tested, and approved before the incident (auto-rollback on failed health checks, for example) keeps working. The line is authorship and review: automation approved in calm times may run; improvisation by an agent in the moment may not.

Action: document agent permissions in the runbook store next to the templates, with two explicit lists: read-only actions allowed, state-changing actions prohibited.

## 3. Guardrails and audit trails for AI actions during incidents

If AI tools participate in an incident, their activity is part of the incident record:

- **Log every AI action.** Each copilot summary, timeline draft, and agent query is written to the incident record with a timestamp, the tool used, and the data sources it touched. If it is not logged, it did not happen, and it should not be repeated.
- **Label AI-generated content.** Timeline entries, status drafts, and postmortem sections drafted by AI are marked as such until a human edits and owns them. In the [postmortem](../templates/postmortem.md), add a short "AI assistance" note: what the copilot did, where it was wrong, and what a human caught.
- **Data handling.** Incident data contains customer impact details, internal URLs, and sometimes secrets that leaked into logs. Use only AI tooling approved for your data classification. Redact secrets and personal data before anything goes to an external model, and confirm your vendor settings do not retain incident data for training.
- **Hallucination checks.** Copilots invent plausible log lines, timestamps, and root causes. Treat every specific claim (a time, an error rate, a deploy ID) as unverified until it matches a linked source. The scribe and IC spot-check claims the same way they would check a report from a new hire under stress.
- **Access scoping.** Give incident agents the minimum read access they need, scoped to the incident's services where your tooling allows it, and revoke temporary access when the incident closes.

Action: add the audit log and the AI assistance note to your postmortem review checklist, so AI involvement is examined in every SEV-1 and SEV-2 review.

## 4. Severity and communication practices, updated

The [severity model](../templates/severity.md) still keys on customer and revenue impact. Two adjustments for 2027:

- **AI and ML service degradation is an impact class.** A model that is up but answering badly (wrong outputs, elevated refusal rates, silent quality drift) is a real incident even with zero errors on the health checks. Score it by user impact like any degradation: wrong answers served to all users can be SEV-2 even though every dashboard for availability is green. Add detection signals (output quality sampling, user report rates) to the monitoring that feeds severity calls.
- **Incidents caused by AI tooling count too.** A bad automated action, a runaway agent cost spike, or a copilot publishing an unapproved update is an incident with a severity, an IC, and a postmortem, not an embarrassment to handle quietly.

Communication practices:

- **Keep the cadence, change the drafting.** SEV-1 and SEV-2 updates still go out every 15 to 30 minutes per the channel checklist. Copilot drafts shorten preparation time, but the comms lead still owns accuracy and tone, and the "Next update by" field in the [status update template](../templates/status_update.md) is a commitment a human makes.
- **Say what you know, mark what you do not.** AI drafts tend to sound confident. Edit for calibrated language: confirmed impact stated plainly, hypotheses labeled as under investigation. Never let a draft upgrade a hypothesis into a cause.
- **Internal and external text stay separate.** Copilots summarize internal detail well and external-safe language badly. Generate the customer-facing version from the approved internal update, not from raw logs or chat.

Action: add the two severity notes to your local copy of the severity model, and add "AI draft reviewed by comms lead" as a step in your status update routine.

## 5. On-call with AI assistance

[ONCALL.md](ONCALL.md) expectations hold: acknowledge within SLA, escalate early, hand off with written state, protect sleep. AI changes the support around those duties, not the duties:

- **Triage briefs on page.** The page arrives with an agent-prepared brief: firing alerts, recent changes, affected services, and the first three runbook links. This cuts the cold-start minutes. The on-call engineer still verifies before acting, per section 3.
- **Written handoffs get easier, and stay mandatory.** The copilot can assemble the handoff note from the timeline and open items. The outgoing engineer reviews and signs it. Follow-the-sun only works if the written state is trustworthy, and AI drafting does not transfer accountability.
- **Escalation is a human call.** An agent may recommend escalation with reasons. It does not page additional teams on its own authority, and a recommendation to stay solo is never a reason to delay escalating when you are stuck. Escalate early rather than stuck solo applies to AI advice too.

Action: pilot the triage brief on one service, measure time-to-first-mitigation and brief accuracy for a month, then decide on wider rollout with data instead of enthusiasm.
