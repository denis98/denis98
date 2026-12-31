# Denis Graipel

**Deutsch** · [English](README.en.md)

**Ich entwickle Softwareprodukte, von der Idee bis zum Betrieb.** Dazu gehören ein Projektmanagement-Tool für kleine Teams, eine Suche für Gesetze, ein Lizenz-Check für Entwickler und eine 3D-Wirtschaftssimulation. Mein Maßstab: Software, die man ohne Handbuch versteht.

An der TUM habe ich Information Systems studiert (Master of Science), also die Verbindung von Organisation und Software. Dieses Wissen steckt in meinen Anwendungen, am stärksten in ProjectFlow. Beruflich entwickle ich als Consultant Data & AI bei der bpc GmbH Compliance-Tools.

[LinkedIn](https://www.linkedin.com/in/denis-graipel/) · [npm](https://www.npmjs.com/~denis98) · [E-Mail](mailto:denis@graipel.de)

## So arbeite ich mit Claude Code

Am weitesten ist der Ablauf bei ProjectFlow:

- **Klare Aufträge:** Agenten holen sich ihre Tickets über meinen eigenen MCP-Server. Jedes Ticket gehört genau einem Agenten, so arbeiten mehrere gleichzeitig in getrennten Git-Worktrees.
- **Entscheidungen bleiben bei mir:** Offene Produktfragen stellt der Agent am Ticket, bevor er baut.
- **Kein Merge ohne Prüfung:** Typprüfung, Linting, Unit- und End-to-End-Tests müssen für den letzten Commit grün sein.
- **Regeln im Repo:** Konventionen und bekannte Fallen stehen in der `CLAUDE.md`, die jeder Agent zu Beginn liest.

Seit Februar 2026 sind in ProjectFlow über 1.100 Pull Requests und mehr als 1.400 Testdateien zusammengekommen. Rund zwei Drittel der Commits nennen Claude als Co-Autor.

## Private Projekte

### ProjectFlow (2026)

Schlankes, selbst hostbares Projektmanagement für kleine agile Teams: Board, Backlog, Wiki, Entscheidungen, Diskussionen, Zeiterfassung und Portfolio-Sicht in einem Tool. KI-Assistenten arbeiten per MCP mit.

`React` `Express` `MongoDB` `Docker`

<p>
<a href="https://denis98.github.io/denis98/"><img src="assets/projectflow-video.de.jpg" width="100%" alt="ProjectFlow: Demo-Video ansehen, 1 Minute 20. Startbild ist das Board mit Aufgaben in Statusspalten (Demodaten)"></a>
<img src="assets/projectflow-planning.jpg" width="24%" alt="ProjectFlow: Sprintplanung mit laufendem Sprint und Aufgabenliste">
<img src="assets/projectflow-analytics.jpg" width="24%" alt="ProjectFlow: Analysen mit gefährdeten Meilensteinen und Prognose">
<img src="assets/projectflow-item-detail.jpg" width="24%" alt="ProjectFlow: Aufgabe mit Abhängigkeiten, Abschlusskriterien und Kommentaren">
<img src="assets/projectflow-knowledge.jpg" width="24%" alt="ProjectFlow: Wiki-Seite im Bereich Wissen">
</p>

Das Demo-Video nimmt eine eigene Pipeline automatisch auf: Playwright spielt die Szenen in der echten App durch und filmt sie, Revideo schneidet daraus das fertige Video, auf Deutsch und Englisch. Ändert sich die Oberfläche, nimmt das Skript es neu auf.

### LawGraph (2026)

Liest Gesetze von gesetze-im-internet.de ein, rekonstruiert ihre Gliederung als Baum und macht sie durchsuchbar, mit LLM-gestützter Erkennung von Verweisen.

`FastAPI` `React` `SQLite`

<p>
<img src="assets/lawgraph.jpg" width="100%" alt="LawGraph: das Arbeitszeitgesetz als Gliederungsbaum mit Abschnitten, Paragraphen und Umgebungsgraph">
<img src="assets/lawgraph-graph.jpg" width="24%" alt="LawGraph: 114 Gesetze und ihre Verweise untereinander als Graph">
<img src="assets/lawgraph-auswertung.jpg" width="24%" alt="LawGraph: Auswertung der zentralen Normen nach PageRank und Verweisen">
</p>

### Lizenzlotse (2026)

Bewertet die Lizenzen aller npm-Abhängigkeiten im Kontext der tatsächlichen Nutzung. Dieselbe Lizenz ist für ein internes Tool harmlos und für SaaS ein Problem.

`TypeScript` `React`

<p>
<img src="assets/lizenzlotse-uebersicht.jpg" width="100%" alt="Lizenzlotse: Ergebnis mit zwei Lizenzkonflikten (Demodaten)">
<img src="assets/lizenzlotse-nutzung.jpg" width="24%" alt="Lizenzlotse: Auswahl, wie die Software genutzt wird">
<img src="assets/lizenzlotse-pakete.jpg" width="24%" alt="Lizenzlotse: Paketliste mit Lizenz und Bewertung">
</p>

### KONTOR (2026)

Wirtschaftssimulation in Anlehnung an die Anno-Spielserie: Süddeutschland um 1847, vom Dorf bis zur Stadt mit Dom, Schloss und Weltausstellung. Mit 70 Waren in verzweigten Produktionsketten, 3D-Grafik und Spielständen, die im Browser erhalten bleiben.

`TypeScript` `three.js` `React`

<p>
<img src="assets/kontor-stadt.jpg" width="100%" alt="KONTOR: Stadt mit Weltausstellung, Schloss und Märkten in 3D">
<img src="assets/kontor-dorf.jpg" width="24%" alt="KONTOR: junger Ort am Fluss mit Bauleiste">
<img src="assets/kontor-dom.jpg" width="24%" alt="KONTOR: große Stadt mit Dom und Theater">
<img src="assets/kontor-warenkette.jpg" width="24%" alt="KONTOR: Produktionskette für Möbel vom Holzfäller bis zu den Bewohnern">
<img src="assets/kontor-reichskarte.jpg" width="24%" alt="KONTOR: Reichskarte mit eigenen Orten und Handelshäusern">
</p>

### KI-Gutachtenlöser (2024–2025)

LangGraph-Agent, der zivilrechtliche Fälle im Gutachtenstil löst, mit Evaluations-Framework, Run-Historie und LLM-as-a-Judge. Entstanden aus meiner Masterarbeit.

`LangGraph` `Python`

### Lern-Umgebungen (2026)

Drei Web-Apps zum Üben: Maschinelles Lernen, Neuronale Netze und Statistik, zusammen 96 Kapitel mit 665 Aufgaben. Man schreibt echten Code im Browser und bekommt sofort Rückmeldung, dazu gibt es gezeichnete Rechenwege, Zieh-Übungen und Quizfragen.

`Python` `PyTorch` `Tornado` `Jupyter` `JavaScript`

<p>
<img src="assets/lernen-code.jpg" width="100%" alt="Lern-Umgebung Neuronale Netze: gelöste Programmieraufgabe zur Attention mit Prüfergebnis (Demodaten)">
<img src="assets/lernen-start.jpg" width="24%" alt="Lern-Umgebung: Startseite mit Fortschritt und Kapiteln">
<img src="assets/lernen-thema.jpg" width="24%" alt="Lern-Umgebung: Einführung in Attention mit Schaubildern">
<img src="assets/lernen-rechenweg.jpg" width="24%" alt="Lern-Umgebung: Rechenweg Schritt für Schritt">
<img src="assets/lernen-ueben.jpg" width="24%" alt="Lern-Umgebung: Rechenschritte in die richtige Reihenfolge ziehen">
</p>

<sub>Bilder aus „Neuronale Netze“, die beiden anderen sind gleich aufgebaut.</sub>

## Öffentliche Projekte

| Projekt | Worum es geht | Technik |
| :-- | :-- | :-- |
| [**feedback-widget**](https://github.com/denis98/feedback-widget) (2026) · [npm](https://www.npmjs.com/package/@denis98/feedback-widget) | Nutzer markieren einen Bereich der Seite und melden Fehler mit annotierbarem Screenshot. Zustellung per signiertem Webhook. | React, TypeScript |
| [**worktree-widget**](https://github.com/denis98/worktree-widget) (2026) | macOS-Widget für Git-Worktrees: zeigt Anzahl, Speicherplatz und ungesicherte Arbeit und räumt Unbenutztes sicher auf. | Swift, WidgetKit |
| [**LawRetriever**](https://github.com/denis98/LawRetriever) (2025) | RAG-Pipeline für deutsche Gesetze: XML-Import, Embeddings und Retriever für LangChain. | LangChain, ChromaDB |
| [**LawMerger**](https://github.com/denis98/LawMerger) (2025) | Arbeitet Änderungsgesetze automatisch in den Gesetzestext ein, mit Vorher-Nachher-Vergleich. Beitrag zum Munich Hacking Legal 2025. | LangGraph, Streamlit |
| [**n8n-nodes-projectflow**](https://github.com/denis98/n8n-nodes-projectflow) (2026) | n8n-Integration für ProjectFlow. | n8n |
| [**cityParticipation**](https://github.com/denis98/cityParticipation) (2022) `veraltet` | Bürgerbeteiligung digital gedacht. Beitrag zum hackaTUM 2022, Challenge der Stadt München. | PHP, Laravel |

## Kenntnisse

- **KI & LLM:** LangGraph, LangChain, RAG, MCP, ChromaDB, LLM-Evaluation
- **Frontend:** React, TypeScript, Vite, Tailwind, Astro
- **Backend & Daten:** Node.js, Express, Python, FastAPI, MongoDB, SQLite
- **Betrieb:** Docker Compose, Nginx, Caddy, MinIO, GitHub Actions, Playwright
