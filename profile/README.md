# SecuryBlack

**Your own cloud, on your own VPS.** SecuryBlack deploys your apps from
GitHub, protects the server and monitors it, from one dashboard. You bring
the server and pay your provider a fixed price.

🌐 Website: https://securyblack.com

---

## What it does

- **Deploys from GitHub** to your own VPS
- **Security audits** with the exact command to fix each finding
- **Encrypted backups**
- **Uptime and heartbeat checks** for sites, backups and cron jobs
- **Server metrics** over OpenTelemetry

BYOS, Bring Your Own Server: Hetzner, OVH, Contabo or any Linux VPS.

## Open source agents

The agents that run on your server are open source and written in Rust.

- [OxiPulse](https://securyblack.com/en/agents/oxipulse): host metrics (CPU, memory, disk, network) to any OTLP backend
- [FerroSentry](https://securyblack.com/en/agents/ferrosentry): read-only security audit of the host
- [Nexus Agent](https://github.com/SecuryBlack/nexus-agent): the tunnel between your server and SecuryBlack

## Get started

Free during the beta. Sign up at [securyblack.com](https://securyblack.com).

---

Built by [Mikel](https://www.linkedin.com/in/mikel-campo-ezpeleta/), solo founder, building
in public.
