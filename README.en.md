# Denis Graipel

[Deutsch](https://github.com/denis98) · **English**

**I build software products, from the idea to running them in production.** They include a project management tool for small teams, a search tool for laws, a license checker for developers and a 3D economic simulation. My benchmark: software people understand without a manual.

I studied Information Systems at TUM (Master of Science), the field where organizations and software meet. That knowledge goes into my applications, most of all into ProjectFlow. In my day job I develop compliance tools as a Consultant Data & AI at bpc GmbH.

[LinkedIn](https://www.linkedin.com/in/denis-graipel/) · [npm](https://www.npmjs.com/~denis98) · [Email](mailto:denis@graipel.de)

## How I work with Claude Code

The workflow is most advanced in ProjectFlow:

- **Clear assignments:** Agents pick up their tickets through an MCP server I built. Each ticket belongs to exactly one agent, so several can work at the same time in separate Git worktrees.
- **Decisions stay with me:** Agents raise open product questions on the ticket before they build.
- **No merge without checks:** Type checks, linting, unit tests and end-to-end tests must pass for the latest commit.
- **Rules in the repo:** Conventions and known pitfalls live in `CLAUDE.md`, which every agent reads first.

Since February 2026, ProjectFlow has accumulated more than 1,100 pull requests and over 1,400 test files. About two thirds of the commits name Claude as co-author.

## Private projects

### ProjectFlow (2026)

Lean, self-hostable project management for small agile teams: board, backlog, wiki, decisions, discussions, time tracking and a portfolio view in one tool. AI assistants work along via MCP.

`React` `Express` `MongoDB` `Docker`

<p>
<a href="https://denis98.github.io/denis98/en.html"><img src="assets/projectflow-video.en.jpg" width="100%" alt="ProjectFlow: watch the demo video, 1 minute 20. The still shows the board with tasks in status columns (demo data)"></a>
<img src="assets/projectflow-planning.en.jpg" width="24%" alt="ProjectFlow: sprint planning with the current sprint and the task list">
<img src="assets/projectflow-analytics.en.jpg" width="24%" alt="ProjectFlow: analytics with milestones at risk and a forecast">
<img src="assets/projectflow-item-detail.en.jpg" width="24%" alt="ProjectFlow: task with dependencies, done criteria and comments">
<img src="assets/projectflow-knowledge.en.jpg" width="24%" alt="ProjectFlow: wiki page in the knowledge area">
</p>

The demo video is recorded automatically by a pipeline I built: Playwright plays the scenes in the real app and films them, and Revideo cuts the finished video, in German and English. When the interface changes, the script records it again.

### LawGraph (2026)

Imports German laws from gesetze-im-internet.de, reconstructs their structure as a tree and makes them searchable, with LLM-assisted detection of cross-references.

`FastAPI` `React` `SQLite`

<p>
<img src="assets/lawgraph.jpg" width="100%" alt="LawGraph: the German Working Hours Act as a tree of parts and sections, with a graph of its surroundings">
<img src="assets/lawgraph-graph.jpg" width="24%" alt="LawGraph: 114 laws and the references between them as a graph">
<img src="assets/lawgraph-auswertung.jpg" width="24%" alt="LawGraph: the most central provisions ranked by PageRank and references">
</p>

### Lizenzlotse (2026)

“License pilot”: assesses the licenses of all npm dependencies in the context of how the software is actually used. The same license can be harmless for an internal tool and a problem for SaaS.

`TypeScript` `React`

<p>
<img src="assets/lizenzlotse-uebersicht.jpg" width="100%" alt="Lizenzlotse: result with two license conflicts (demo data)">
<img src="assets/lizenzlotse-nutzung.jpg" width="24%" alt="Lizenzlotse: choosing how the software is used">
<img src="assets/lizenzlotse-pakete.jpg" width="24%" alt="Lizenzlotse: package list with license and assessment">
</p>

### KONTOR (2026)

Economic simulation inspired by the Anno game series: southern Germany around 1847, from a village to a city with a cathedral, a palace and a world's fair. With 70 goods in branching production chains, 3D graphics and saved games that persist in the browser.

`TypeScript` `three.js` `React`

<p>
<img src="assets/kontor-stadt.jpg" width="100%" alt="KONTOR: city with world's fair, palace and markets in 3D">
<img src="assets/kontor-dorf.jpg" width="24%" alt="KONTOR: young settlement by the river with the build menu">
<img src="assets/kontor-dom.jpg" width="24%" alt="KONTOR: large city with cathedral and theatre">
<img src="assets/kontor-warenkette.jpg" width="24%" alt="KONTOR: production chain for furniture, from the lumberjack to the residents">
<img src="assets/kontor-reichskarte.jpg" width="24%" alt="KONTOR: map of the realm with own towns and trading houses">
</p>

### AI legal case solver (2024–2025)

LangGraph agent that solves German civil law cases in the formal style of a legal opinion (“Gutachtenstil”), with an evaluation framework, run history and LLM-as-a-judge. It grew out of my master's thesis.

`LangGraph` `Python`

### Learning environments (2026)

Three web apps for practice: machine learning, neural networks and statistics, 96 chapters with 665 exercises in total. You write real code in the browser and get immediate feedback, along with illustrated calculations, drag-and-drop exercises and quiz questions.

`Python` `PyTorch` `Tornado` `Jupyter` `JavaScript`

<p>
<img src="assets/lernen-code.jpg" width="100%" alt="Neural networks learning environment: solved coding exercise on attention with the check result (demo data)">
<img src="assets/lernen-start.jpg" width="24%" alt="Learning environment: start page with progress and chapters">
<img src="assets/lernen-thema.jpg" width="24%" alt="Learning environment: introduction to attention with diagrams">
<img src="assets/lernen-rechenweg.jpg" width="24%" alt="Learning environment: a calculation step by step">
<img src="assets/lernen-ueben.jpg" width="24%" alt="Learning environment: dragging calculation steps into the right order">
</p>

<sub>Images from the neural networks app; the other two work the same way. Apart from ProjectFlow, the screenshots on this page show the German user interface.</sub>

## Public projects

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [**feedback-widget**](https://github.com/denis98/feedback-widget) (2026) · [npm](https://www.npmjs.com/package/@denis98/feedback-widget) | Users mark an area of the page and report bugs with a screenshot they can annotate. Delivered by signed webhook. | React, TypeScript |
| [**worktree-widget**](https://github.com/denis98/worktree-widget) (2026) | macOS widget for Git worktrees: shows how many there are, their disk space and unsaved work, and safely cleans up unused ones. | Swift, WidgetKit |
| [**LawRetriever**](https://github.com/denis98/LawRetriever) (2025) | RAG pipeline for German laws: XML import, embeddings and a retriever for LangChain. | LangChain, ChromaDB |
| [**LawMerger**](https://github.com/denis98/LawMerger) (2025) | Automatically works amending acts into the text of a law, with a before-and-after comparison. Entry for Munich Hacking Legal 2025. | LangGraph, Streamlit |
| [**n8n-nodes-projectflow**](https://github.com/denis98/n8n-nodes-projectflow) (2026) | n8n integration for ProjectFlow. | n8n |
| [**cityParticipation**](https://github.com/denis98/cityParticipation) (2022) `outdated` | Digital citizen participation. Entry for hackaTUM 2022, City of Munich challenge. | PHP, Laravel |

## Skills

- **AI & LLM:** LangGraph, LangChain, RAG, MCP, ChromaDB, LLM evaluation
- **Frontend:** React, TypeScript, Vite, Tailwind, Astro
- **Backend & data:** Node.js, Express, Python, FastAPI, MongoDB, SQLite
- **Operations:** Docker Compose, Nginx, Caddy, MinIO, GitHub Actions, Playwright
