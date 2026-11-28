# computator1200

**Automation · backend services · applied ML · LLM tooling**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/computator1200/hermes-ircx-plugin?style=for-the-badge&label=ircx%20stars&color=8957E5" alt="Stars" />
  <img src="https://img.shields.io/github/license/computator1200/hermes-ircx-plugin?style=for-the-badge&color=3DA639" alt="License" />
  <img src="https://img.shields.io/github/last-commit/computator1200/hermes-ircx-plugin?style=for-the-badge&color=5865F2" alt="Last commit" />
</p>

---

I build tools that do an actual job: API integrations that hold up under real
traffic, bots and adapters that speak awkward protocols properly, and ML models
that get wired into something usable instead of being left in a notebook.
Lately that includes LLM systems, and measuring whether they actually work.
Mostly Python, occasionally C when something needs to be genuinely fast.

---

## 🔧 Featured Projects

### [tome](https://github.com/computator1200/tome) - series-aware translation for books
A self-hosted workspace that translates whole book series, not single pages.
Every page goes through one model call carrying the series context: a glossary,
summaries of earlier volumes and a graph of characters, places and relations,
all scoped so that volume 3 never sees a volume 12 spoiler. Includes a reader
with overlay or side-by-side translation, per-volume name-drift and cost
reports, PDF/EPUB export, and a librarian agent with 26 tools that repairs the
library instead of describing what went wrong. 112 tests run on every push.

`Python` · `FastAPI` · `React` · `TypeScript` · `SQLite` · `LLMs` · `knowledge graphs`

### [parcel-pigeon-evals](https://github.com/computator1200/parcel-pigeon-evals) - an eval harness that checks its own judge
Built in one evening to answer "should this support bot go live?" with numbers.
Keeps three signals separate because they fail differently: deterministic
checks, an LLM judge and blind human calibration of that judge. Each case runs
three times, so flaky results are counted as flaky rather than as fixes, and a
held-out split shows whether a fix generalises. The write-up reports what the
numbers do not support as carefully as what they do.

`Python` · `LLM-as-judge` · `evals` · `uv` · `Ollama`

### [hermes-ircx-plugin](https://github.com/computator1200/hermes-ircx-plugin) - IRCv3 platform adapter
A platform adapter that speaks IRCv3 properly: full SASL (PLAIN / EXTERNAL /
SCRAM), CHATHISTORY persistence, observe-mode operation and runtime channel
agency. CI runs on every push; 91 tests passing, MIT licensed.

`Python` · `IRCv3` · `SASL` · `pytest` · `GitHub Actions`

### [Music-recommender](https://github.com/computator1200/Music-recommender) - two recommendation paradigms, one system
Collaborative filtering implemented as an autoencoder that reconstructs the
user-item interaction matrix, alongside content-based retrieval built on a
two-tower model that embeds tracks into a latent space for k-nearest-neighbour
queries.

`Python` · `TensorFlow` · `Autoencoders` · `Two-tower retrieval`

### [ecoweatherfit](https://github.com/computator1200/ecoweatherfit) - forecasting pipeline with guardrailed generation
7-day weather forecasting from a Random Forest baseline and an LSTM trained on
historical Meteostat data, combined with live OpenWeatherMap integration. The
recommendation layer generates conversational output but is clamped behind
deterministic heuristics so it cannot invent advice - a small case study in
letting a model be useful without letting it hallucinate.

`scikit-learn` · `LSTM` · `FastAPI` · `guardrails`

### [RED-autosnatch](https://github.com/computator1200/RED-autosnatch-top-100-with-tokens) - API automation with real accounting
Discovers high-value torrents across categories, filters out anything already
snatched or seeding, tracks token spend down to the last unit, and hands off to
qBittorrent. Written against a live third-party API, so it carries the failure
handling that implies.

`Python` · `REST APIs` · `Automation`

---

## ⚙️ Also on the workbench

- **[gemini-subagent](https://github.com/computator1200/gemini-subagent)** - A Claude Code skill for delegating work to the Gemini CLI headlessly. Encodes three patterns: single-shot delegation, genuinely parallel co-development against a frozen contract, and live ACP steering with mid-flight cancellation. Design goal was keeping intermediate traces out of the parent agent's context entirely.
- **[osu-lazer-beatmap-import](https://github.com/computator1200/osu-lazer-beatmap-import)** - Native C utility using libzip to batch-import large beatmap collections, with pause/resume, graceful signal handling and per-file error logging.
- **[IEUK-2025-Engineering-Sector-Skills-Project](https://github.com/computator1200/IEUK-2025-Engineering-Sector-Skills-Project)** - Server log analysis separating human from non-human traffic, and quantifying the downtime cost to a three-person engineering team.
- **[ZTE-MC888-ddns-updater](https://github.com/computator1200/ZTE-MC888-ddns-updater)** - Polls a router's admin API and repairs its dynamic DNS registration when it silently drops, keeping a remote tunnel reachable.
- **[MAL-List-Editor](https://github.com/computator1200/MAL-List-Editor)** - Bulk list editor for MyAnimeList.
- **[gta-afk](https://github.com/computator1200/gta-afk)** - Input-simulation utility driving a virtual controller, with hotkey toggling and clean shutdown.

---

## 🤝 Contributions

- **[ChonkVid](https://github.com/Maya2314/Oh-Lawd-He-Comin)** (team project) - Prompt-injection epidemiology: measures how fast a self-spreading prompt crosses a live fleet of Mistral agents, then writes and tests a vaccine against it. I contributed the managed-agent session route, ask-by-voice, the map soundscape, the CI pipeline (tests, detector control arm, Docker build from a clean clone, MCP handshake) and the docs.
- **[matrix-mcp-server](https://github.com/mjknowles/matrix-mcp-server)** - Fix so the client waits for a fully prepared sync instead of failing on the first transient sync state (open PR).

---

## 🛠️ Toolbox

- **Languages:** Python · TypeScript · C · Rust · C++ · JavaScript · PowerShell
- **Backend & web:** FastAPI · Node.js · React · Next.js
- **Data & ML:** TensorFlow · scikit-learn · Pandas
- **LLM systems:** agent tooling · MCP · evals and LLM-as-judge · retrieval and graph memory
- **Infrastructure:** Docker · Linux · GitHub Actions · self-hosted services

---

<p align="center">
  <img src="profile-summary-card-output/nord_dark/1-repos-per-language.svg" alt="Top Languages by Repo" />
  <img src="profile-summary-card-output/nord_dark/2-most-commit-language.svg" alt="Top Languages by Commit" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=computator1200&theme=nord&hide_border=true" alt="GitHub Streak" />
</p>
