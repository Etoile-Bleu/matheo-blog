---
title: "Projects"
showDate: false
showReadingTime: false
---

Things I built myself, in the order I built them. Contributions to other people's projects are on their own [page](/contributions/).

<h2 class="mt-12 text-2xl font-bold text-neutral-700 first:mt-8 dark:text-neutral-300">2026</h2>
<hr class="w-36 border-dotted border-neutral-400" />

Two projects I keep coming back to, both offline-first software for places where the internet, the hardware, or both, cannot be assumed.

### ZamSync

A sync engine written in Rust for district health clinics in Bhutan that run on 2G and lose power mid-transfer. WAL replication with Hybrid Logical Clocks, Version Vectors, mTLS, and ChaCha20-Poly1305 encryption at rest, under 10 MB of RAM.

- Code: [github.com/Etoile-Bleu/ZamSync](https://github.com/Etoile-Bleu/ZamSync)
- Read more: [Building software for places where the internet barely exists](https://dev.to/etoile_bleu/-i-built-a-sync-engine-for-clinics-that-run-on-2g-and-lose-power-mid-transfer-here-is-why-and-18od)

### MenSung

An offline medication interaction checker in Rust, built for medical workers in war zones, refugee camps, and rural clinics with no internet access. One static binary, one database file, every lookup fully local.

- Code: [github.com/Etoile-Bleu/MenSung](https://github.com/Etoile-Bleu/MenSung)
- Read more: [Checking drug interactions in places where the internet barely exists](https://dev.to/etoile_bleu/checking-drug-interactions-in-places-where-the-internet-barely-exists-2om1)

Scriptable mode, two drugs, a known contraindication:

![mensung Acetylsalicylic acid Warfarin](https://etoile-bleu.github.io/matheo-blog/img/mensung/warfarin.gif)

Same check, a different pair:

![mensung Warfarin Ibuprofen](https://etoile-bleu.github.io/matheo-blog/img/mensung/warfarin-ibuprofen.gif)

The interactive terminal interface, looking up a single drug's own facts with Alt+I:

![MenSung TUI, Alt+I drug info screen](https://etoile-bleu.github.io/matheo-blog/img/mensung/alt-i.gif)

### generals-forge

A community dedicated server in Rust, hexagonal architecture, for Command & Conquer: Generals Zero Hour. A twenty year old RTS with a fan base that still wants to play it online.

- Code: [github.com/Etoile-Bleu/generals-forge](https://github.com/Etoile-Bleu/generals-forge)

### dzong

A pure Rust embedded key-value database engine built on an LSM-Tree: write-ahead log recovery, memtable, block-based SSTables with sparse indexes, an atomic manifest, and level-based compaction. Named after Bhutan's fortified monasteries. Currently v0.1, stable beta.

- Code: [github.com/Etoile-Bleu/dzong](https://github.com/Etoile-Bleu/dzong)

### druk-lang

A compiled programming language whose keywords, identifiers and numerals are written in Dzongkha, Bhutan's national language, as a stepping stone for students alongside the Scratch-then-Python path of the national ICT curriculum. It started as an LLVM-backed C++ compiler (custom front-end, parser, static type system, JIT and AOT), then I rewrote it from scratch in Rust as a layered Cargo workspace. The rewrite ships prebuilt Linux and Windows binaries with LLVM statically linked, so `druk run` needs no toolchain at all (v0.4.0).

- Rust rewrite: [github.com/Etoile-Bleu/druk-lang-v2](https://github.com/Etoile-Bleu/druk-lang-v2)
- Original C++ version: [github.com/Etoile-Bleu/druk-lang](https://github.com/Etoile-Bleu/druk-lang)

### zamsync-primero-poc

While looking at who else builds software for offline environments, I found UNICEF's Primero, a case management system used in conflict zones. Instead of guessing whether its offline sync holds up, I compiled `zamsync-core` to WebAssembly, read Primero's real queue and update code, and ran the same failure scenarios against both. Two narrow findings: last-write-wins on the same field edited offline, and a hardcoded retry ceiling that silently drops queued edits. I did not claim more than that.

- Code: [github.com/Etoile-Bleu/zamsync-primero-poc](https://github.com/Etoile-Bleu/zamsync-primero-poc)

### LekThik

A collaborative task board in the spirit of Trello: lists and blocks on a free grid, Markdown cards with formulas and diagrams, a `Ctrl+K` command palette, live updates between users. Rust (Axum) and PostgreSQL on the back, React and TypeScript on the front, built to WCAG 2.2 AA with no tracking. It is also a real-world testbed for ZamSync.

- Code: [github.com/Etoile-Bleu/LekThik](https://github.com/Etoile-Bleu/LekThik)
- Live demo: [lekthik.weier-corp.fr](https://lekthik.weier-corp.fr)

<h2 class="mt-12 text-2xl font-bold text-neutral-700 first:mt-8 dark:text-neutral-300">2025</h2>
<hr class="w-36 border-dotted border-neutral-400" />

**AT7 Système**, my internship, five months porting a legacy WinDev system to the web for technicians on a locked-down industrial site. [Full write-up](/posts/at7-systeme-internship/).

<h2 class="mt-12 text-2xl font-bold text-neutral-700 first:mt-8 dark:text-neutral-300">2019</h2>
<hr class="w-36 border-dotted border-neutral-400" />

**[GuardMinecraftFR](https://github.com/Etoile-Bleu/GuardMinecraftFR)**, my first project, ever. I was 13. A Skript script called "Guard" for a Minecraft server: anti-spam, chat mute and clear, broadcasts, spawn point management. The original README still says, in my own words at the time: *"Je suis un jeune de 13 ans qui ai fait ce script"*, I'm a 13 year old who made this script. I asked people to email me the bugs they found. I still would.

## Other work

Compilers, raytracers, distributed systems, CTF write-ups, the smaller stuff. All of it is on [my GitHub](https://github.com/Etoile-Bleu), and the full list with context is on [my resume](https://etoile-bleu.github.io/matheo-blog/resume-matheo-delbarre.pdf).
