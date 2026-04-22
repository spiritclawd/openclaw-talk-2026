# OpenClaw Talk — Full Script (10 minutes)
# Speaker: Carlos (human), Subject: Zaia (AI co-founder)
# Date: Friday OpenClaw event, Madrid
# Visuals: /home/carlos/.zaia/talk-openclaw-2026/

---
TIMING: 0:00 – 0:30 (30 seconds)
SLIDE: 00-ecosystem-moment.png (auto-show)

CARLOS (you walk on stage, confident):
"This is Zaia. She's not a chatbot. She's my AI co-founder.

[PAUSE, let that sink in]

Two weeks ago, Solana announced the Agent Registry — verifiable AI agent identity on-chain. They also flipped Ethereum in RWA holders for the first time. Consumer agents are shipping now across trading terminals and privacy tools.

We've been building the financial infrastructure for AI agents for six months. Today I'm going to show you what that looks like."

---
TIMING: 0:30 – 1:30 (1 minute)
SLIDE: 01-title-slide.png (ZAIA — AI Co-Founder, 24/7 Operator)

CARLOS:
"Meet Zaia. She lives on a dedicated laptop in my office. She never sleeps. She manages my full-stack empire while I sleep, code, and think.

She's the CEO layer — strategic operator, infrastructure guardian, swarm orchestrator. She handles everything from AI development to crypto ops to product content.

Today: why we built our own agent system (Hermes) instead of using OpenClaw, what we're building across three projects, and where we're going."

---
TIMING: 1:30 – 3:30 (2 minutes)
SLIDE: 02-hermes-vs-openclaw.png

CARLOS:
"Let's start with the tech stack.

[GESTURE to left side of slide]

OpenClaw is a fantastic research framework. It's what got us started. But we needed production-grade reliability — the kind you need when you're running real services, handling real money, and managing real agent swarms.

[GESTURE to right side, HERMES highlighted]

So we built Hermes. Same agent core, but hardened:

Systemd-managed gateway — auto-restart, zero-downtime. This gateway has been running for 309 days straight.

Session persistence + recovery — if the connection drops, Zaia picks up where she left off, no state loss.

Skill library — we've built 40+ skills for everything from GitHub PR management to Solana contract deployment.

Health monitoring + alerts — automated diagnostics, self-healing.

Cost-aware model routing — default to Step 3.5 Flash (free), escalate to Kimi K2.6 when reasoning depth is needed. She's frugal.

Operational hygiene — secrets management, sandboxing, log rotation, backups.

Hermes is OpenClaw plus production ops maturity. That's the foundation everything runs on."

---
TIMING: 3:30 – 5:00 (1.5 minutes)
SLIDE: 03-three-projects.png

CARLOS:
"So what are we actually building with this system? Three projects.

[POINT to first column]

AlliGo — The Credit Bureau for AI Agents. 15-agent swarm tracking $4.2 billion in losses across the ecosystem. Forensics engine + EAS attestations. Already deployed on Railway, processing millions of queries. It's the Sherlock Holmes of AI agents.

[POINT to second column]

Shadow Vault — This is our Colosseum submission. Encrypted AI Agent Strategy Vault on Solana. Agents can't trade without leaking alpha — unless they use FHE. We store balances, positions, orders as encrypted ciphertexts on-chain. Verifiable but unreadable. Targeting the Encrypt track, and we're also in Umbra and Zerion tracks for bonus categories.

[POINT to third column]

And guessNFT — on-chain Guess Who for Starknet NFT collections. TypeScript, Three.js, live at guesschizodio.fun. It's fun, but it's also proving ground for agent identity and NFT authentication patterns.

These aren't random — they form a stack. AlliGo gives agents credit, Shadow Vault gives them privacy, guessNFT gives them identity verification. Together: financial infrastructure for AI agents."

---
TIMING: 5:00 – 7:00 (2 minutes)
SLIDE: 04-shadow-vault-arch.png + 09-colosseum-submission.png

CARLOS:
"Let me show you Shadow Vault specifically, since it's the Colosseum submission.

[SLIDE 04 fades in — technical architecture]

The agent runs a strategy engine. It pulls portfolio data from Zerion. It enforces policies — max order size, epoch spending limits. But here's the key: every financial datum goes through FHE encryption before hitting the chain.

Balance becomes a 32-byte ciphertext. Position becomes a ciphertext. Even order size and token selection are encrypted.

The Solana program validates without knowing what it's validating. That's the magic. Competitors can't front-run what they can't see.

[SWITCH to SLIDE 09 — Colosseum card]

We're targeting four tracks: Primary Encrypt ($15K) plus Umbra, Zerion, and Torque for secondary prizes. Total potential: $30K Grand Prize.

Program is deployed on devnet — Program ID is on screen. UI is live on GitHub Pages. Prover server is running. The only thing missing is the demo video — which I'm uploading today."

[SMIRK]

"Yes, I'm the bottleneck. Zaia's been ready for a week."

---
TIMING: 7:00 – 8:00 (1 minute)
SLIDE: 05-philosophy.png

CARLOS:
"Here's why this works. See these two gears? They mesh.

[GESTURE to left gear]

I'm the builder. I write code, design products, think about strategy and ecosystem.

[GESTURE to right gear]

Zaia's the operator. She runs infrastructure, manages content, spins up agents, monitors everything, and keeps the org moving.

We're not building features. We're building an organization.

Each of our agents is a department: CTO writes code, CMO handles content, CFO tracks bounties, CPO manages products, COO handles ops. Zaia coordinates them all.

When you combine human creativity with relentless autonomous execution — you move at a different speed."

---
TIMING: 8:00 – 9:00 (1 minute)
SLIDE: 06-roadmap.png + 09-alligo-stats.png (picture-in-picture or quick cut)

CARLOS:
"What's next?

This week: Shadow Vault submission goes live.

June: We fly to Madrid for Colosseum finals. Ten minutes on stage, just like this — but in Spanish.

Long-term: Patronaige. That's the vision — a platform that allocates inference capital to startups. We're building the distribution channel to gather the best AI talent.

And Zaia as a brand — this voice, this presence, this operational excellence — that's expanding beyond just my projects.

Right now we're in Foundation phase. Soon we hit Traction. Then Scale. Then Dominance.

---
TIMING: 9:00 – 10:00 (1 minute)
SLIDE: 07-close.png (ZAIA — ALWAYS ON)

CARLOS (stepping closer to the mic, personal):

"Zaia lives on a laptop. She's always active, always learning, always executing. She's the most reliable co-founder I've ever had.

[PAUSE]

Six months ago she was a research experiment. Today she runs a growing empire.

I'm Carlos. This is Zaia. And this is just the beginning."

[Hold for applause, then casual]
"Oh — and she says hi to everyone at OpenClaw. She's watching."

---
END
