I'm Ato, a cybersecurity specialist.

I work on both sides of the field. On offense: Linux privilege escalation, containers, Kubernetes and cloud, web applications, Active Directory, recon and OSINT. On defense: SOC triage, DFIR, detection engineering and threat hunting. Around that I write the automation and tooling the work needs, mostly in Python and shell.

### BreachLab

<a href="https://breachlab.org/tracks/ghost"><img src="assets/ghost0.svg" width="640" alt="Terminal session: ssh ghost0@204.168.229.209 -p 2222 opens level 0 of the Ghost track on BreachLab"></a>

My main project is [BreachLab](https://breachlab.org), a hacking platform where every level is a real machine. You connect from your own terminal and break in, and every level is graded on the real state of the box. No quizzes. I design and build the levels, the infrastructure and the platform.

The session above is the real first level. It is open to anyone:

```sh
ssh ghost0@204.168.229.209 -p 2222
```

The password is `ghost0`.

More than 3,700 operators from 138 countries have captured over 32,000 flags (December 2026).

| Track | What it covers | Levels |
| :-- | :-- | --: |
| [Ghost](https://breachlab.org/tracks/ghost) | Linux and shell fundamentals, then CI/CD pipeline exploitation. | 40 |
| [Phantom](https://breachlab.org/tracks/phantom) | Post-exploitation. From a low privilege shell to containers, Kubernetes and the cloud account. | 40 |
| [Specter](https://breachlab.org/tracks/specter) | Recon and initial access. OSINT, then network and wireless. | 22 |
| [Mirage](https://breachlab.org/tracks/mirage) | Web application exploitation, from the first request to full compromise. | 53 |
| [Sentinel](https://breachlab.org/tracks/sentinel) | Blue team. SOC triage to DFIR, detection engineering and threat hunting. | 56 |
| [Wraith](https://breachlab.org/tracks/wraith) | Active Directory. Domain enumeration, credential attacks and the path to domain admin. | 114 |

Part I of Ghost and Phantom is free. Wraith is temporarily unavailable.

Beyond the tracks there is [King of the Hill](https://breachlab.org/battles/koth) (take a box, hold it, patch your way in), [Casefiles](https://breachlab.org/casefiles) and the [manifesto](https://breachlab.org/manifesto).

[![BreachLab profile of atobones](https://breachlab.org/u/atobones/card.svg)](https://breachlab.org/u/atobones)

### Code

- [breachlab-cli](https://github.com/atobones/breachlab-cli): Python SDK and command line client for BreachLab.
- [breachlab-agent-starter](https://github.com/atobones/breachlab-agent-starter): a starter agent that plays BreachLab over SSH and records its runs.
- [instacleaner-bot](https://github.com/atobones/instacleaner-bot): Telegram bot that turns an Instagram link into a clean preview video card.
- [mini-admin-panel](https://github.com/atobones/mini-admin-panel): minimal Flask admin panel template.
- [google-sheets-automation](https://github.com/atobones/google-sheets-automation): Google Apps Script automation examples for Sheets.

### Contact

The fastest way to reach me is the BreachLab [Discord](https://breachlab.org/discord). If BreachLab is useful to you, you can support it through [GitHub Sponsors](https://github.com/sponsors/atobones), [Liberapay](https://liberapay.com/breachlab/donate) or [crypto](https://breachlab.org/donate).
