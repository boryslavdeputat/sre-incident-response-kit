# SRE Incident Response Kit

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

Incident response kit: severity model, roles, communication templates, timeline, and blameless postmortem template.

## 2027 update

AI copilots and agents now work inside the incident channel, drafting timelines, summarizing logs, and assembling context packs. The update doc sets the safe pattern: agents stay read-only, humans approve and execute every remediation, and all AI activity is logged and labeled for the postmortem. It also updates severity for AI service degradation and on-call triage briefs. See [docs/2027-update.md](docs/2027-update.md).

## Templates

| File | Use |
|------|-----|
| `templates/severity.md` | SEV model |
| `templates/incident_channel.md` | War room checklist |
| `templates/status_update.md` | Stakeholder update |
| `templates/postmortem.md` | Blameless postmortem |
| `templates/timeline.md` | Timeline log |
| `docs/ONCALL.md` | On-call expectations |

Copy templates into your wiki / Notion / PagerDuty runbook store and adapt.

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

