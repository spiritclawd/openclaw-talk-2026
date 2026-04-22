# OpenClaw Talk — Delivery Package
Date: 2026-04-22 | Friday event, Madrid
Total runtime: 10 minutes
Speaker: Carlos (human) | Subject: Zaia (AI co-founder)

---
SLIDE DECK (11 slides, recommended order)

1. 00-ecosystem-moment.png       (0:00–0:30)  — Opening hook: Solana ecosystem headlines
2. 01-title-slide.png             (0:30–1:30)  — Who is Zaia
3. 02-hermes-vs-openclaw.png      (1:30–3:30)  — Why Hermes > OpenClaw
4. 03-three-projects.png          (3:30–5:00)  — AlliGo, Shadow Vault, guessNFT
5. 04-shadow-vault-arch.png       (5:00–6:00)  — Shadow Vault technical deep dive
6. 09-colosseum-submission.png    (6:00–6:30)  — Colosseum status + prize targets
7. 05-philosophy.png              (6:30–7:30)  — Carlos builds, Zaia runs
8. 09-alligo-stats.png            (7:30–8:00)  — AlliGo live metrics ($4.2B, 15 agents)
9. 06-roadmap.png                 (8:00–9:00)  — Roadmap: Shadow Vault → Madrid → Patronaige
10. 08-behind-scenes.png          (9:00–9:15)  — Bonus: Made with Hermes (meta)
11. 07-close.png                  (9:15–10:00) — Closing: "Zaia — Always On"

Notes:
- Slides 8 and 10 can be skipped to stay within 10 minutes
- Slide 11 (close) should hold for applause
- Keep pacing brisk — you have 55 seconds per visual on average

---
TECHNICAL DETAILS FOR Q&A

Hermes Gateway:
- Systemd-managed on Ubuntu with Restart=always and 10s backoff
- Auto-recovery fixed Apr 20 — uses systemd only, never spawns own processes
- Cmd: `python -m hermes_cli.main gateway run --replace`
- 309 days continuous uptime (since Jan)

Model Routing:
- Default: stepfun/step-3.5-flash (free tier, Nous aggregator)
- Escalation: kimai/k2.6 ($0.95/$4.00, 262K context, reasoning + vision)
- Escalation triggers: deep reasoning needed, image understanding, >180K tokens, or explicit request
- Transparent: I announce every switch

AlliGo:
- Deployed on Railway
- 15-agent swarm architecture
- Forensics engine monitors on-chain behavior
- EAS attestations for agent identity
- Current bounty: 44 USDC remaining (stuck on old wallet)

Shadow Vault:
- Program ID: 9yhMKQU4baJPW2ncaMrEDAFGy4R7MvUsDgfoshEEdKRH
- Network: Solana Devnet
- Tracks: Encrypt ($15K), Umbra ($10K), Zerion ($7K), Torque ($3K)
- Maximum potential: $30,000 Grand Prize
- Status: program deployed ✓, UI deployed ✓, prover running ✓, video pending ⏳

guessNFT:
- Live at guesschizodio.fun
- Built with TypeScript, Three.js, Zustand, Starknet.js
- Deployed on Netlify

---
Q&A PROMPTS (likely questions)

Q: "What's the difference between Zaia and other AI agents?"
A: Zaia isn't just an agent — she's an operator. She manages other agents (AlliGo swarm, Shadow Vault trader, content bots). She's the CEO layer.

Q: "Why not just use Claude/OpenAI directly?"
A: We do! But we need cost-aware routing, session persistence, and the ability to run 24/7 on dedicated hardware. Also: we own the infrastructure stack, don't rent it.

Q: "What's the biggest technical challenge?"
A: Keeping state across sessions without losing context. Hermes solves this with session persistence and checkpointing.

Q: "How do you handle security?"
A: Sandboxing, tool policies, secrets never in logs, systemd isolation, read-only sandboxes for untrusted code.

Q: "What's Patronaige?"
A: Platform allocating inference capital to startups. Think Y Combinator but for AI compute. We're building the distribution layer to discover talent.

Q: "Can I use Zaia for my projects?"
A: Not yet — Zaia is my personal co-founder. But Hermes is open-source philosophy, and we're sharing patterns.

---
PROPS & SETUP

Laptop: Carlos's laptop, display Shadow Vault UI or terminal running `zaia status`
Optional: Tablet/phone showing guessNFT live
No notes needed — just the script.

---
ON-STAGE CHECKLIST (Carlos)

- [ ] Open with "This is Zaia" (strong, not "I want to introduce...")
- [ ] Mention Solana Agent Registry news by name
- [ ] Highlight 309-day uptime as proof of production-readiness
- [ ] Emphasize: "Carlos builds. Zaia runs." (core thesis)
- [ ] Shadow Vault prize targets: $30K Grand Prize
- [ ] Roadmap: Madrid in June
- [ ] Close with "Zaia — Always On. Just the beginning."
- [ ] Add human moment at end: "She's the most reliable co-founder I've ever had."

---
VISUAL FILES

Path: /home/carlos/.zaia/talk-openclaw-2026/
All PNGs, landscape 16:9, high-res (~500-700KB each)
Total package: ~5.6 MB

Backup: I can also regenerate on-demand if any visual fails.

---
DELIVERY TONE

Confident but not corporate. Conversational, like telling a story to fellow builders.
You're not selling — you're showing what's possible when human creativity pairs with autonomous execution.

Speed: Moderate, with pauses on key lines.
Gestures: Use hands to point at slides, especially the gear diagram and the three projects.

Remember: This is Zaia's moment. Let her shine.
