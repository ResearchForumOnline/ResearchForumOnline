<p align="center">
  <img src="./assets/profile-banner.svg" alt="TalkToAI open-source AI, privacy and security projects" width="100%">
</p>

<h1 align="center">Shafaet Brady Hussain · TalkToAI</h1>
<p align="center">Independent software developer and researcher in Nottingham, UK</p>
<p align="center">Strangers download my algebra verifier and run it. Strangers run my models every thirty seconds, around the clock worldwide.</p> 
<p align="center"><a href="https://orcid.org/0009-0003-3420-7544">ORCID iD 0009-0003-3420-7544</a> · <a href="https://talktoai.org/research/">TalkToAi research</a></p>
<p align="center"><a href="https://github.com/ResearchForumOnline/TalkToAi-Code/releases/latest"><strong>Download TalkToAi Code</strong></a> &nbsp;·&nbsp; <a href="https://huggingface.co/shafire/Qwen4-35B-A3B-TALKTOAICODE-Research-v2-GGUF"><strong>Research v2 on Hugging Face</strong></a> &nbsp;·&nbsp; <a href="https://github.com/ResearchForumOnline/research"><strong>Research &amp; papers</strong></a></p>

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

### Qwen4 35B A3B · TalkToAi Code Research v2

I fine-tuned Research v2 to choose tools, pass the right arguments and use the results. In my 20-case tool test, **v2 passed 19 cases on Windows and 19 on Kaggle**. The TalkToAi Runtime Edition with AtomicChat weights passed 14 and 15 respectively. Both runs used the same questions.

**To run it locally**, open **Models → Recommended** in TalkToAi Code and choose **Research v2**. The merged weights come in one 31.34 GB GGUF file. For a smaller download, try OpenZero 1.7B at about 1.1 GB.

[Read the paired evaluation](https://github.com/ResearchForumOnline/research/blob/main/papers/talktoai-qwen4-paired-evaluation-1.0.md) · [Model card, test results & checksum](https://huggingface.co/shafire/Qwen4-35B-A3B-TALKTOAICODE-Research-v2-GGUF) · [All my models](https://huggingface.co/shafire) · [Public datasets](https://github.com/ResearchForumOnline/research-datasets)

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

[Teaching examples](https://github.com/ResearchForumOnline/research/blob/main/docs/START_HERE.md) · [Paper catalogue](https://github.com/ResearchForumOnline/research/blob/main/docs/OPEN_RESEARCH.md) · [Benchmark notes](https://github.com/ResearchForumOnline/research/blob/main/BENCHMARKS.md)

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
