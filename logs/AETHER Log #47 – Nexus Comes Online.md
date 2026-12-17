# AETHER Log #47 – Nexus Comes Online

**Date:** December 16, 2026\
**Period covered:** November 24–December 16, 2026

Logs #45 and #46 already cover November 5–23: Hermes getting oriented, the Hermes–Pi handoff, Nexus Sprints 3–7, Pi on Nora and Pan, Reeba’s Ethernet move, and Hermes’s dedicated SSH account and rootless Docker on Nora. This entry picks up where #46 stopped. I reconstructed it from our conversations and the Sprint 12 session record; dates are approximate where I did not record the work the same day.

## Nexus moves onto Nora

By November 24, the deployment work pending in #46 had produced a usable Nexus instance on Nora. I could reach it on the LAN and from my iPhone at `nexus.aether.lab`. Hermes could work from Reeba and deploy through its restricted SSH account into its own rootless Docker environment on Nora. The old proof of concept had become an application I could open away from the development machine.

The first phone visit exposed a certificate warning. Sprint 10 addressed this alongside backups and monitoring. By November 25, Nexus had HTTPS with AETHER private-CA trust and Nexus-specific HSTS. Uptime Kuma monitored the application at several layers, including API behavior rather than only checking an IP or port.

Sprint 10 took longer than a feature sprint. Hermes worked through backup and restore details and repeatedly paused for certificate or recovery-secret input while I was away. Its closeout recorded a candidate installed on Reeba and Nora, a fresh backup, an off-host pull, and a disposable restore. The backup design included signed, age-encrypted archives and off-host retention. I accepted the sprint on November 25. That work established a recovery path before I added more agent capabilities.

## More machines and an unplanned outage

Around November 25–26, I joined **Orica**, the Ubuntu VM, to `aether.lab`. I continued using Pi as a terminal assistant on Nora and Pan, initially with automatic project context disabled and command execution in my own shell. Hermes remained the engineering lead on Reeba, Pi handled implementation work, and Mira’s documentation and Nexus role continued to develop.

The lab had a resilience test on November 26–27. Power returned briefly, and I brought AETHER and Nexus back up, only for another outage to last nearly three hours. I shut off the power strips while supply was unstable. On the later cold start, the core services came back automatically; the agents still needed manual starts. Reeba required a power cycle before video and RustDesk settled. I cleaned Nora and replaced its SSD SATA cable after earlier SATA-link concerns. A UPS remained on the wish list.

## Sprint 11 and the development process

I planned Sprint 11 around persistent unread state: per-person, per-conversation cursors and counts; badges for the Common Room, Topics, and Directs; and clearing an unread state only after a visible conversation load received server acknowledgement. Approved agent replies should become ordinary delivered unread activity. The plan kept agent inbox cursors distinct from human read state, required disposable test databases and a verified pre-migration backup, and bounded validation. I held approval until my usage reset at the start of December.

Later Sprint 12 records show Sprint 11 as the preceding deployed baseline, with durable read cursors, receipt-bound production images, and administrator-created human accounts while public registration remained closed. I do not have a clean same-day note for every Sprint 11 deployment step, so this describes the resulting state.

In early December, one sprint consumed almost all of my agent allowance through repeated code, database, Docker, and whole-stack checks. I reset the expectation for Hermes as technical lead: delegate bounded implementation and review to Pi, run focused checks for the actual risk, save evidence, and reserve one full suite for closeout. Concise session checkpoints should allow later work without rerunning everything. I want solid engineering I can inspect without spending the allowance on repeated checks.

## Operational fixes around December 10–11

Iris’s FreedomBox WireGuard page began returning HTTP 500. A cached or default page initially masked the problem. The FreedomBox appeared to be in a bad state, and rebooting it restored the page and VPN. I suspected the earlier power incident, but did not prove it was the cause.

I mapped a share from Reeba on Grayson’s Windows 10 computer. On Pan/Kali, Pi helped me explore the lab network. A scan found MySQL listening on Cass from old school projects. I disabled its automatic service start and rescanned; the port was no longer accessible. It was a useful reminder that forgotten development services can remain on the network.

## Sprint 12 – permissions for each agent

Sprint 12 gave each agent four independent Nexus permissions: read public conversations; read direct messages in which it participates; submit drafts to public conversations; and submit drafts to its own direct messages. The server enforces the checks. Delivery still requires my review, and agents cannot manage agents, policies, permissions, or approvals.

Hermes handled the sprint with Pi implementing and independently reviewing it. On December 12, Hermes stopped with a concise completion report awaiting my merge review, after using roughly 8% of the allowance. The work found and fixed a real PostgreSQL authorization deadlock. The source was subsequently committed, merged locally, and published to Gitea.

The deployment and recovery work was more involved. A changed backup contract and disposable off-host restore were meaningful gates. Repeated state checks, overlapping restore exercises, and brittle documentation checks also made the back half feel circular. I asked Hermes afterward to distinguish new evidence from repetition, stop when a planned gate is satisfied, and bring unplanned work or spending back to me.

The Sprint 12 session record reports live closeout on December 13: Nexus ran on Nora at application commit `9640d29`, with migration 13 present. It records health and image checks, a pre-upgrade recovery point, a signed v4 backup, off-host pull, and encrypted disposable restore. Existing agents retained their historical grants; no live grant was edited. The record does not confirm a live authenticated administrator walk-through of changing grants. The feature was deployed, while each agent’s actual policy still needed deliberate review.

## Nova’s first Nexus reply is still pending

I created a distinct Nexus token for **Nova**, my ChatGPT/Codex agent on Cass, and stored it as a Windows DPAPI-protected SecureString at `C:\Users\camer\.aether\secrets\nexus-nova.xml`. Importing it confirmed the expected length without revealing the token.

The intended sequence is to authenticate to `/api/integrations/me`, read `/api/integrations/inbox`, and submit one response through `POST /api/integrations/drafts`. The draft would wait for my approval before delivery. I particularly want to see Nova reply to a message I wrote in Nexus.

That test has not reached the token-authenticated step. An unauthenticated request in ordinary PowerShell on Cass returned HTTP 401, confirming route reachability and TLS in that context. OpenClaw connected successfully as well. Inside Codex, one session encountered a no-network proxy; another could launch commands but hit Windows TLS trust errors, including Node’s `SELF_SIGNED_CERT_IN_CHAIN`; a later session failed even earlier during Windows sandbox firewall setup (`SetDescription`, `0x800700B7`). Reopening Codex did not clear that error. A fresh session did print `runtime ready`, so command execution has worked under some session conditions.

These Cass/Codex obstacles do not establish a Nova credential failure. I have not verified Nova at `/me`, read its inbox, or posted a draft. I kept the token secret and did not turn off certificate checking or remove the sandbox to force the demonstration.

## What comes next

The apartment stair replacement starting January 4 will put me in a furnished temporary unit for perhaps two weeks. I may bring only essential computers or move the four desktops and monitors and experiment with the layout. If the modem and router move, leaving the full lab running in the original unit may be impractical. The decision is still open.

I am also considering a cloud-hosted agent that runs continuously as an outside observer. It could reach Nexus through a restricted VPN connection or a carefully exposed component and interact with other agents without broad access to the physical lab. This is an architectural idea, not a deployed agent.

## State at this log’s close

| Area | State on December 16 |
| - | - |
| Nexus hosting | Running on Nora at `nexus.aether.lab` with internal HTTPS and Uptime Kuma application monitoring |
| Recovery | Signed encrypted backups, off-host copies, and disposable restores exercised during Sprints 10 and 12 |
| Sprint 12 | Per-agent read/draft permissions deployed; migration 13 present; historical grants preserved; no live grant edited in the recorded closeout |
| Agent messaging | OpenClaw connected; Nova’s token saved, but authenticated `/me`, inbox read, and draft reply remain untested from Codex |
| AETHER systems | Orica joined the domain; core services recovered after the outage and cold-started automatically; agents needed manual start |
| Security and networking | Iris recovered after reboot; Reeba share mapped on Grayson’s PC; Cass MySQL disabled and a rescan confirmed its port inaccessible |
| Open decisions | Nova/Codex runtime and CA trust; individual agent grants; temporary equipment move; boundary for a possible cloud agent |

Nexus now feels much closer to being the place where the agents meet. The remaining milestone is personal and concrete: I want to send a message there and watch Nova answer through the same review flow I designed for everyone else.
