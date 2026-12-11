# Using Claude Code Remote Control with our HPC cluster

*Claude Code Remote Control on institute HPC: briefing for discussion.*
Briefing paper for discussion with management. Status of product documentation as of 10 December 2026.
Markdown version of [Claude_RemoteControl_HPC_briefing.pdf](Claude_RemoteControl_HPC_briefing.pdf).

> **Update (added in this repository version):** an **Open OnDemand** setup is being trialled on
> the institute HPC as well. It corresponds to option C in [Section 5](#5-question-3-workarounds-that-do-not-need-remote-control)
> (browser terminal via the HPC portal) and would give browser access to Claude Code on the
> cluster without Remote Control.

## 1. Summary

Our group runs an AI coding assistant (Claude) inside a container on the institute's own HPC cluster,
and we operate it from a web browser. The current tool (Claude Science) allows this through a local web
address. Its successor, Claude Code, offers the same thing through a feature called Remote Control. Our
organisation's Claude account must switch that feature on, and it is currently off.

**Key points**

- Remote Control does not open the HPC to the internet. The cluster only makes outgoing, encrypted
  connections, the same kind it already makes whenever the assistant is used.
- Code, data and computation stay on our cluster. The browser only shows the conversation and sends
  typed instructions.
- The feature is off by default. Our account Owner can switch it on or off centrally at any time and can
  limit it to named people.
- On the Enterprise plan, access can be limited to the institute network/VPN (IP allowlist). Each
  browser or phone can also be required to be registered as a trusted device.
- The main new item to approve is that the conversation transcript is stored by Anthropic while a
  session is connected. This needs to be reconciled with our data-handling rules (see Section 3).

**Recommendation:** approve a time-limited pilot for named users with the safeguards in Section 6. If
approval is not possible, Section 5 lists ways to work that do not need Remote Control at all.

## 2. What we want to do, and what changes

Today, the assistant runs in an Apptainer container on an HPC node, and we reach it with a browser
through the institute network. We deliberately avoid giving the assistant our SSH keys, so it cannot log in
to other systems on our behalf. With Remote Control, the assistant still runs in the same container on the
same node. The browser connection now passes through Anthropic's service instead of a direct port on
the cluster:

```
┌────────────────────────────┐   HPC dials out    ┌──────────────────────────────┐   Browser dials out   ┌──────────────────────────────┐
│ Institute HPC node          │   (HTTPS 443)      │ Anthropic service             │   (HTTPS)             │ Your browser / app            │
│ Claude Code in Apptainer    │ ─────────────────▶ │ Relays messages (TLS)         │ ◀──────────────────── │ claude.ai/code or Claude app  │
│  • Data + code stay here    │                    │ Checks org policy, account,   │                       │  • Signed in with institute   │
│  • Commands run here        │                    │   device and IP               │                       │    account (SSO + MFA)        │
│ Only OUTBOUND connections   │                    │ Stores session transcript     │                       │  • No direct link to HPC      │
└────────────────────────────┘                    └──────────────────────────────┘                       └──────────────────────────────┘
```

No inbound port is opened on the HPC; nothing on the internet can connect to the cluster directly.

Anthropic's documentation states that the local session "makes outbound HTTPS requests only and never
opens inbound ports on your machine". It registers with the Anthropic API and polls for work. All traffic is
encrypted with TLS, the same as any normal Claude Code session.

## 3. Question 1: Is it safe to switch on? Arguments for management

### 3.1 Arguments in plain language

| Concern | What actually happens |
|---|---|
| "Will outsiders be able to get into our cluster?" | No new door is opened. The HPC makes only outgoing connections and accepts nothing incoming. This is a smaller network exposure than running a web server on a cluster port, which is our current approach. |
| "Does our data leave the institute?" | Files and computation stay on the cluster. Note that any use of a cloud AI assistant, whether or not Remote Control is on, sends the text the assistant reads and writes to Anthropic for processing. Remote Control does not change this. Its addition is that, while connected, the session transcript (messages, Claude's responses and tool activity) is stored on Anthropic servers to keep devices in sync. |
| "Who can control a session?" | Only someone signed in to the same institute account (SSO with multi-factor authentication). The web link by itself is not a key. Sessions end when the process on the HPC stops. |
| "Can we switch it off again?" | Yes, centrally. When the Owner turns Remote Control off, already-connected sessions (recent Claude Code versions) are disconnected at their next policy refresh, which happens about once an hour. IT can also block it on individual machines with the `disableRemoteControl` managed setting. |
| "Is this all-or-nothing for the whole institute?" | No. It is off by default on Team and Enterprise plans. On Enterprise with custom roles, a user needs a specific "Claude Code remote control" permission, so a small pilot group can be given access while everyone else stays without it. |
| "What about stolen laptops or phones?" | With Trusted Devices on, each browser, phone or desktop app must be enrolled after a full sign-in before it can view or steer sessions. Older sign-ins require re-verification (e.g. biometrics or passkey). Users can see and revoke their enrolled devices. |

### 3.2 Remaining risks and how to reduce them

| Remaining risk | Mitigation |
|---|---|
| A compromised institute Claude account could issue commands on the HPC with the user's permissions. | SSO + MFA; Trusted Devices; IP allowlist (Section 4); container with read-only mounts where possible; no SSH keys or cloud credentials inside the container; run with Claude Code's sandbox enabled. |
| Transcripts stored at Anthropic may contain sensitive data, e.g. human-subject or patient-derived data that the assistant read. | Agree with the Data Protection Officer which datasets are in scope. Keep identifiable data out of sessions. Check the retention terms of our contract. Organisations on Zero Data Retention or the HIPAA configuration cannot enable Remote Control at all. |
| Users leaving sessions running unattended. | Tie sessions to Slurm jobs with wall-time limits, so they end automatically. |

Overall, Remote Control does not add new network exposure. The decision is mainly about data
governance (stored transcripts) and account security. Both are handled with existing institute policies
such as SSO, MFA and data classification.

## 4. Question 2: Can it be restricted to the institute network (e.g. 10.x) / VPN?

**Short answer:** yes, if we are on the Enterprise plan. It cannot be done with a "10.%" rule, though. It is
done with the institute's public internet addresses.

10.x.x.x addresses are private and only exist inside the institute. When a cluster node or a VPN-connected
laptop talks to Anthropic, Anthropic sees the institute's public egress address (the firewall/NAT address
or the VPN exit address). The allowlist must contain those public ranges. IT networking can provide them.
The effect is what was intended: users off the VPN are refused.

- A Claude Enterprise organisation has its own IP allowlist (public beta, up to 1,000 IPv4/IPv6 entries).
  The Owner configures it under **Organization settings → Organization and access**.
- It covers the Claude web, desktop and mobile apps, and Claude Code when signed in with a Claude
  account. Both ends of a Remote Control session are therefore covered: the HPC side and the
  browser/phone side.
- **Important side-effect:** the allowlist applies to the whole organisation's use of Claude, not only to
  Remote Control. Once it is on, nobody (Owners included) can reach Claude from unlisted networks. All
  office, VPN and HPC egress addresses must be listed first.
- Changes take up to about 15 minutes to apply, and longer for connections that are already open.

If we are on the Team plan, there is no IP allowlist. In that case the practical controls are the Remote
Control toggle, Trusted Devices, and our own firewall. The firewall could, for example, allow the HPC's
outbound access to Anthropic only from designated nodes.

## 5. Question 3: Workarounds that do not need Remote Control

All three options below keep the assistant on the HPC. In each, the user holds the SSH login and the
assistant never receives SSH keys. They use only standard institute access (SSH/VPN) and need no
change to the Claude organisation settings.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Terminal + tmux** | SSH to the cluster (on VPN). Start a Slurm interactive job. Inside a tmux session, run `apptainer exec … claude`. Detach, and re-attach later from any institute machine. | Simplest. Nothing new to approve. Sessions survive disconnects. | Terminal-only interface. No phone access. |
| **B. VS Code Remote-SSH + Claude Code extension** | VS Code on the laptop connects over the user's own SSH to a compute node (ProxyJump via the login node). The Claude Code extension runs on the cluster side. | Graphical editor and file browser, close to the current experience. Claude only sees the cluster. | Some HPC centres restrict VS Code server processes on login nodes, so use compute nodes. Needs a desktop machine. |
| **C. Browser terminal via HPC portal or SSH tunnel** | Use the cluster's web portal (e.g. Open OnDemand, if available) or JupyterLab / code-server started inside the Apptainer image. Reach it via the portal or `ssh -L`, and run `claude` in its terminal. | Closest to the current `claude-science serve` URL workflow. Only a browser is needed. Stays inside the institute network. | Ports on shared nodes are visible to other cluster users, so the service must use token or password authentication. Check that the HPC usage policy allows it. |

> **Update:** an Open OnDemand setup (option C via the HPC portal) is currently being trialled.

**Not recommended:** services that tunnel a cluster port to the public internet, such as ngrok or public VS
Code tunnels. They open the cluster to the outside and would likely breach HPC policy. They are also less
safe than Remote Control.

## 6. Proposed pilot: settings checklist for the account Owner

| # | Setting / action | Purpose |
|---|---|---|
| 1 | Enable Remote Control at [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) | Allows the feature (off by default) |
| 2 | Enterprise: restrict to a pilot role (custom role with the "Claude Code remote control" permission) | Only named users can use it |
| 3 | Turn on **Require trusted devices** (Organization settings → Capabilities → Remote sessions) | Only registered browsers/phones can steer sessions |
| 4 | Enterprise: IP allowlist with institute public egress and VPN exit ranges (from IT networking) | Enforces on-site or VPN use |
| 5 | Confirm SSO + MFA is enforced for Claude accounts | Protects the account that controls sessions |
| 6 | DPO sign-off on which data may be used in sessions; check transcript retention terms | Data governance |
| 7 | Users: no SSH keys or cloud credentials in the container; sessions run as Slurm jobs with wall-time limits; sandbox on | Limits the impact of any misuse |
| 8 | Review after 3 months; Owner can switch off centrally at any time | Reversible decision |

## Sources

- Anthropic, Remote Control documentation: https://code.claude.com/docs/en/remote-control
- Anthropic, Deploy managed settings: https://code.claude.com/docs/en/managed-settings
- Anthropic, IP allowlisting: https://platform.claude.com/docs/en/manage-claude/ip-allowlist
- Claude Help Center, Restrict access to Claude with IP allowlisting: https://support.claude.com/en/articles/13200993
- Secondary summaries (cross-checked against the above): clauderemotecontrol.com, caprock.dev, aicatchup.com,
  industrycontents.com (Nov–Dec 2026).

*Several of the controls described here (IP allowlist, some Enterprise admin features) are in beta and may change. Confirm
the plan type (Team vs Enterprise) and current settings with the account Owner before deciding.*
