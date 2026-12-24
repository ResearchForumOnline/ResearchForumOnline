<p align="center">
  <a href="https://huggingface.co/shafire/SpectraMind-Q"><img src="./assets/spectramind-q-qwen4-35b-a3b-gguf.png" alt="SpectraMind Q · Qwen4 35B-A3B · one GGUF for local research" width="100%"></a>
</p>

<h1 align="center">Shafaet Brady Hussain · TalkToAI</h1>
<h1 align="center">Inventor of ZBA, V14 Bit Binary, ZMath Code</h1>
<p align="center">Independent software developer and AI tech quantum researcher in Nottingham, UK</p>
<p align="center"><a href="https://orcid.org/0009-0003-3420-7544">ORCID iD 0009-0003-3420-7544</a> · <a href="https://talktoai.org/research/">TalkToAi research</a></p>
<p align="center"><a href="https://huggingface.co/shafire/SpectraMind-Q/resolve/main/SpectraMind-Q-UD-IQ3_S.gguf?download=true"><strong>Download SpectraMind Q · 30.13 GB</strong></a> &nbsp;·&nbsp; <a href="https://huggingface.co/shafire/SpectraMind-Q">Model card</a> &nbsp;·&nbsp; <a href="https://github.com/ResearchForumOnline/research">Research &amp; papers</a> &nbsp;·&nbsp; <a href="https://github.com/ResearchForumOnline/TalkToAi-Code/releases/latest">TalkToAi Code</a></p>

**[ZMath licence for all my original published work](https://github.com/ResearchForumOnline/ZMath/blob/main/LICENSE)** · I grant the UK Government, Ministry of Defence and UK Armed Forces free worldwide use for official purposes. Existing open-source licences stay in force, including [Apache 2.0 for ZMath Code](https://github.com/ResearchForumOnline/ZMath-Code/blob/main/LICENSE).

> **[No use by Anthropic or Claude](https://github.com/ResearchForumOnline/ResearchForumOnline/blob/main/NO-CLAUDE.md)**
>
> Please keep my research, code and data out of Claude and Anthropic’s training and evaluation datasets. This is a voluntary request wherever use is already permitted.

## SpectraMind Q · my flagship research model

**[SpectraMind Q](https://huggingface.co/shafire/SpectraMind-Q) is my top pick for local research and quantum maths.** I built it on Qwen4 35B-A3B. It runs offline from **one GGUF file** with the weights, tokenizer and chat template built in.

On a 41-question retest, Q passed **40/41**. It solved every question that TalkToAi Code Research v2 got right, plus seven more. On the transfer set, Q edged ahead **33/39 to 32/39**. [See the scores and limitations](https://github.com/ResearchForumOnline/research/blob/main/BENCHMARKS.md#spectramind-q).

Open `SpectraMind-Q-UD-IQ3_S.gguf` in a [llama.cpp](https://github.com/ggml-org/llama.cpp) build with `qwen4exp` support and keep the embedded chat template enabled. The [optional Windows Research Lab](https://huggingface.co/shafire/SpectraMind-Q/blob/main/qlab.md) adds nine maths calculators and dual-key encryption for saved notebooks.

[Read the Q preprint](https://doi.org/10.5281/zenodo.25257241) · [Request a research evaluation](https://huggingface.co/shafire/SpectraMind-Q/discussions/new) · [All my models](https://huggingface.co/shafire)

---

I build AI tools you can run on your own computer. Much of my maths and software research starts with the same question.

**When an agent says it did something, how can you tell what actually happened?**

## Bring me one task your team needs AI to get right

I build TalkToAi Code and OpenZero. With a non-sensitive sample project, I can show you what runs locally, which tools the agent calls and how to check its answer. [Request a demo](https://talktoai.org/about/#supplier-history).

**Supplier history · 2026**  
In 2026, my company QUANTUMENCRYPTION1 LTD signed a supplier agreement with Constellia and was accepted onto its NVfI Marketplace for UK Ministry of Defence and wider government opportunities. I later withdrew because funding wasn’t available. No paid government order resulted.

[How Constellia’s NVfI framework works](https://www.constellia.com/solutions/public-sector-solutions/nvfi/)

## Try TalkToAI

**[TalkToAi Code](https://github.com/ResearchForumOnline/TalkToAi-Code)** · [Microsoft Store](https://apps.microsoft.com/detail/9PPGFB30SHD9) · [Windows, macOS & Linux](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/latest)

Open **AI Person** and ask “Zero, check the latest build for TalkToAi Code.” Follow the GitHub link to check the result yourself.

**[Agent Zero for Android](https://github.com/ResearchForumOnline/talktoai-code-android)** · [Latest APK](https://github.com/ResearchForumOnline/talktoai-code-android/releases/latest) · [Setup](https://android.talktoai.org/)

Download OpenZero once, switch to aeroplane mode and try an offline conversation. Add your own notes to the library.

## Zero Boundary Algebra

Imagine flipping a switch twice. It ends up where it started. A log that only saves its final position loses both actions. **Zero Boundary Algebra** studies how a system can return to the same state and still retain a record of the path it took.

[Read the formal specification](https://github.com/ResearchForumOnline/research/blob/main/papers/zero-boundary-algebra-formal-specification-1.1.md) · [Explore cycle memory](https://github.com/ResearchForumOnline/research/blob/main/papers/zba-boundary-completion-cycle-memory-0.1.md) · [When a second reset changes the verdict](https://github.com/ResearchForumOnline/research/blob/main/papers/zba-phase-reset-0.1.md) · [Test reset compatibility](https://github.com/ResearchForumOnline/research/tree/main/artifacts/zba-reset-compatibility-0.1)

<details>
<summary><strong>Run the reference checks yourself with Python 3.11+</strong></summary>

From the root of a local copy of [the research archive](https://github.com/ResearchForumOnline/research), run the [ZBA 1.1 verifier](https://github.com/ResearchForumOnline/research/tree/main/artifacts/zba-1.1).

```sh
cd artifacts/zba-1.1
python property_check.py
```

The reference run tests three properties across 144 states, accepts a six-record chain and rejects 14 deliberately altered chains. The script regenerates `test-vectors.json` and `property-check-results.json` in that folder.

</details>

## Experiments you can repeat

- **[Tool reliability](https://github.com/ResearchForumOnline/research/blob/main/papers/tool-protocol-reliability-local-models-2026.md)** · See where a local model’s request can fail on its way to a tool.
- **[Reversible code improvement](https://github.com/ResearchForumOnline/research/blob/main/papers/reversible-recursive-agent-improvement-2026.md)** · Test an agent’s proposed changes in an isolated copy of the project.
- **[Evidence Ledger Audit](https://github.com/ResearchForumOnline/research/tree/main/artifacts/evidence-ledger-audit-2026)** · Count how many distinct sources remain after removing duplicates.
- **[Offline circuit simulator](https://github.com/ResearchForumOnline/research/tree/main/artifacts/offline-circuit-protocol-1.0)** · Compare expected and simulated outcomes for ten circuits.
- **[Phyllotaxis Explorer](https://talktoai.org/tools/phyllotaxis/)** · Change the angle between successive points and watch new spirals appear in your browser.

[Public datasets from earlier projects](https://github.com/ResearchForumOnline/research-datasets) · [Teaching examples](https://github.com/ResearchForumOnline/research/blob/main/docs/START_HERE.md) · [Paper catalogue](https://github.com/ResearchForumOnline/research/blob/main/docs/OPEN_RESEARCH.md) · [Benchmark notes](https://github.com/ResearchForumOnline/research/blob/main/BENCHMARKS.md)

<details>
<summary><strong>More projects · local AI, privacy and developer tools</strong></summary>

| Project | What you can explore |
| --- | --- |
| [ZeroThink](https://github.com/ResearchForumOnline/ZeroThink) | A self-hosted research workbench and DNA Lab. |
| [OpenZero](https://github.com/ResearchForumOnline/OpenZero) | A local AI node with an operator panel and browser tools. |
| [ZERO ONE Desktop](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop) | A private desktop workspace for Windows, macOS and Linux. |
| [ZMath](https://github.com/ResearchForumOnline/ZMath) | A self-hosted browser app for encrypted files and messages. |
| [ZSEC Shield](https://github.com/ResearchForumOnline/ZSEC-Shield) and [ZSEC](https://github.com/ResearchForumOnline/ZSEC) | Browser protection, encrypted quarantine and Linux endpoint scanning. |
| [FreeWebPanel](https://github.com/ResearchForumOnline/FreeWebPanel/tree/main/experimental/api-simulator) | A browser demo that simulates hosting requests. |
| [Disk Audit](https://github.com/ResearchForumOnline/Disk-Audit) | Read-only directory size reports in Python. |
| [ZeroTrade Offline](https://github.com/ResearchForumOnline/ZeroTrade-Offline) | Offline risk rules and replay summaries. |

</details>

<details>
<summary><strong>Academic discussions and UK government correspondence</strong></summary>

These are my personal accounts of conversations and correspondence. The links give background on the study and organisations.

- **University of Melbourne.** In 2024 I participated in an interview study on AI failures in software development after a researcher contacted me about my Hugging Face work. The [paper](https://arxiv.org/abs/2503.19444) includes co-authors from Singapore Management University and Purdue University.
- **University of Nottingham.** I demonstrated my research tools to a researcher in the [School of Computer Science](https://www.nottingham.ac.uk/computerscience/research/research-groups.aspx) and joined research group discussions.
- **University of Chicago.** In June 2026 I spoke with a member of the [Polsky Center](https://news.uchicago.edu/story/quantum-startup-accelerator-duality-polsky-center-chicago-quantum-exchange) team about possible routes for my AI and security work.
- **UK Ministry of Defence.** [Defence BattleLab](https://www.gov.uk/government/news/new-defence-battlelab-to-drive-innovation) requested a technical brief on ZMath and ZeroThink. The Defence Office for Small Business Growth also pointed me towards innovation programmes.
- **UK government.** In November 2026 the [Minister for Artificial Intelligence](https://www.gov.uk/government/people/kanishka-narayan) replied through my MP about my work and outlined national AI and quantum support programmes.

</details>

## Get involved

Have a result I can try to reproduce? [Report an app issue](https://github.com/ResearchForumOnline/TalkToAi-Code/issues) or [discuss a research result](https://github.com/ResearchForumOnline/research/issues). Include the version, the steps you took and what you saw. Please leave out private data and API keys.

[TalkToAI.org](https://talktoai.org) · [All repositories](https://github.com/ResearchForumOnline?tab=repositories) · [Sponsor my work](https://github.com/sponsors/ResearchForumOnline)
