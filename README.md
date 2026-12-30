<!-- jeh-aesthetic-v1 -->
<div align="center">

# Thomas D. Jarvis · Research Devlog & Archive Account

[![Primary GitHub](https://img.shields.io/badge/Primary_Public_GitHub-github.com%2Fjarvist0254-0ea5e9?style=for-the-badge&logo=github)](https://github.com/jarvist0254)
[![JE Horizon](https://img.shields.io/badge/JE_Horizon-jehorizon.com-0f172a?style=for-the-badge)](https://jehorizon.com)
[![Pool Forge](https://img.shields.io/badge/Pool_Forge-Multi--GPU_Local_AI-10b981?style=for-the-badge)](https://jehorizon.com/poolforge/)
[![Hugging Face](https://img.shields.io/badge/Models-huggingface.co%2Ftjarvis91-f59e0b?style=for-the-badge)](https://huggingface.co/tjarvis91)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PtuHZDv5ju)

</div>

---

## Thomas Jarvis

I build Windows apps, web platforms and local-AI systems, and I check them carefully before they ship. I'm the founder of **[JE Horizon](https://jehorizon.com)** (J.E Herizon LLC), hold CompTIA Security+, Network+ and A+, and served in the U.S. Army National Guard.

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for questions, benchmarks, and early access.

**Main account, products and open source:** [github.com/jarvist0254](https://github.com/jarvist0254) · **Portfolio:** [jarvist0254.github.io](https://jarvist0254.github.io) · **Company:** [jehorizon.com](https://jehorizon.com) · **Models:** [huggingface.co/tjarvis91](https://huggingface.co/tjarvis91) · **Social platform:** [bsideme.com](https://bsideme.com)

### [Pool Forge](https://jehorizon.com/poolforge/)

Our flagship Windows 11 app splits one local AI model across NVIDIA cards in the same PC. In the demo, an RTX 5070 Ti and an RTX 5050 run Qwen3-32B together. Each card still has its own memory limit. [Check the hardware requirements](https://jehorizon.com/poolforge/#requirements) or [read the illustrated guide](https://jehorizon.com/help/poolforge/how-to-use/). Microsoft Store certification is pending.

### Shipped

The US Microsoft Store catalog listed nine Windows apps under J.E Herizon LLC on December 13, 2026.

| App | What it does | Built with |
|---|---|---|
| [Qovaryx](https://apps.microsoft.com/detail/9PM4GV91FGFC) | ETF portfolio rebalancing and Market Heat for Windows | Python, aiohttp, Electron, SQLite |
| [OmniHorizon AI CRM](https://apps.microsoft.com/detail/9NJSG0QJ7WCF) | Offline-first CRM: customers, inventory, quotes to invoices, phone barcode scanning | Python, SQLite, Ed25519 licensing |
| [ContractorDesk (Line)](https://apps.microsoft.com/detail/9NZQV4GSJTJH) | Back office for trade contractors, with a hosted [web desk](https://line.jehorizon.com/) | Next.js, Postgres, Fly.io, MSIX |
| [CutoverCheck](https://apps.microsoft.com/detail/9MWGM28H0KZC) | Read-only PC-migration check that proves copied files match by SHA-256 | C#, .NET, WinUI |
| [RevLatch](https://apps.microsoft.com/detail/9MTLXPDK0LLR) | Diffs revised PDF drawing sets and records a decision for each change | Python, PySide6 |
| [ScopeStamp](https://apps.microsoft.com/detail/9NGKPNG4KC03) | Turns extra work and approvals into a numbered change-order packet | Python, PySide6 |
| [FilePerch](https://apps.microsoft.com/detail/9NQXV7HD0MMX) | File search and storage review with hash-verified cleanup | Python, PySide6 |
| [PyRe GPU](https://apps.microsoft.com/detail/9MZPG0LSZS31) | Python script workbench with CPU, RAM and VRAM budgets and GPU routing | Python, PySide6, CUDA |
| [Wittlet](https://apps.microsoft.com/detail/9PD8F625136L) | Offline desktop AI companion running a local model sized to the PC | Python, GGUF runtime |

**Live on the web:** [jehorizon.com](https://jehorizon.com) (Cloudflare Pages and Workers) and [BsideMe](https://bsideme.com), a profile, business-page and community platform built with FastAPI, React, Postgres and Fly.io.

**Open source:** [Herizon Linux](https://jehorizon.com/herizon-linux/) is a Debian 13 desktop with a CPU-local AI controller you can switch off. [Download RC3](https://jehorizon.com/herizon-linux/download/), [read the release notes](https://jehorizon.com/herizon-linux/release-notes/) or [browse the source](https://github.com/jarvist0254/herizon-linux).

### Bleeding Edge

My research lab for local, sovereign AI: models that run on hardware you own, with results reported as measured.

- **Crystallization.** This is my training-data technique. It condenses repeated patterns into a few weighted "crystal" rows that the model learns first, before the noisy replay data, and keeps them only if a held-out evaluation gate passes. The first shard compressed its source 24.3× into 4,602 rows. [First published here on 19 May 2026](https://github.com/thron-j/qovaryx-ai-research/blob/3fdbe7137db30287fb09c1ba99d9c9247f70adcf/research/legacy_brain_crystallization.md); the [current paper](https://jehorizon.com/research/legacy-brain-crystallization/) has the method and measurements.
- **[Compact models](https://huggingface.co/tjarvis91).** Base models from 50M to 3B parameters on a custom decoder and tokenizer, plus ten 50M task specialists.
- **Replay harness.** Paired historical replay with preregistered, hash-sealed hypotheses. It reports negative results plainly: nothing tested cleared the bar for real money.
- **Engineering factory.** Separate AI lanes handle spec, implementation, independent review and escalation. No lane reviews its own work.
- **Research devlog:** [qovaryx-ai-research](https://github.com/thron-j/qovaryx-ai-research)

### Where the code lives

This account keeps the public [research devlog](https://github.com/thron-j/qovaryx-ai-research); most other work here is private. Open-source projects and product documentation are on [github.com/jarvist0254](https://github.com/jarvist0254): [herizon-linux](https://github.com/jarvist0254/herizon-linux), [research](https://github.com/jarvist0254/research) and [the-harness](https://github.com/jarvist0254/the-harness).

### Stack

Python · TypeScript · C# · PowerShell · SQL · PySide6/Qt · WinUI/.NET · FastAPI · Next.js/React · Postgres · SQLite · Cloudflare Workers/Pages · Fly.io · Docker · Stripe · PyTorch · Ollama/GGUF · MSIX packaging and signing

### Contact

Reach me through [jehorizon.com](https://jehorizon.com/support/).

## License

Original profile prose is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Logos, badges, and linked third-party materials retain their respective terms.

## Attribution

Credit for the original profile prose.

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

```bibtex
@misc{jarvis2026thronj,
  author = {Jarvis, Thomas D.},
  title = {Thomas Jarvis GitHub profile},
  year = {2026},
  url = {https://github.com/thron-j/thron-j},
  note = {Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju
