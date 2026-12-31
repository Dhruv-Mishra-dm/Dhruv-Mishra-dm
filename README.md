<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/terminal-dark.svg">
  <img src="./assets/terminal-light.svg" width="100%" alt="Dhruv Mishra: B.Tech CSE (AI) at Medicaps University, open to AI and ML internships. I build software and ML systems, and test them before I trust them.">
</picture>

Third-year B.Tech CSE (AI) student at Medicaps University, Indore. I'm looking for AI and ML engineering internships, and software development roles are welcome too. [LinkedIn](https://www.linkedin.com/in/dhruv-mishra-8008dm/) is the quickest way to reach me.

Most of what I build sits around a model: getting useful output from an LLM, checking it against something real, and keeping a person in the loop where it matters. The habit I care about most is testing my own claims.

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Dhruv-Mishra-dm/ledger-meeting-execution"><img src="./assets/proj-ledger.jpg" width="100%" alt="Ledger dashboard in demo mode"></a>
<h3><a href="https://github.com/Dhruv-Mishra-dm/ledger-meeting-execution">Ledger</a> · <a href="https://ledger-zcji.onrender.com">try it live</a></h3>
<p>Meeting transcripts in, decisions and tasks out. An LLM extracts owners and deadlines with the transcript lines behind them, flags when a meeting contradicts an earlier decision, and nothing reaches GitHub Issues until a person approves it.<br><sub>The demo's first load can take a minute. Sign-in details are in the repo.</sub></p>
<p><code>Python</code> <code>FastAPI</code> <code>React</code> <code>102 tests</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Dhruv-Mishra-dm/IMovies"><img src="./assets/proj-imovies.jpg" width="100%" alt="IMovies seat map"></a>
<h3><a href="https://github.com/Dhruv-Mishra-dm/IMovies">IMovies</a></h3>
<p>Cinema seat booking where two people can click the same seat at the same moment and only one gets it. Ten-minute holds, simulated payments and refunds that happen exactly once, enforced by transactions and idempotency keys.</p>
<p><code>React</code> <code>Node.js</code> <code>MongoDB</code> <code>Socket.IO</code> <code>~190 tests</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://dhruv-mishra-dm.github.io/hauntproof/"><img src="./assets/proj-hauntproof.jpg" width="100%" alt="Hauntproof workspace"></a>
<h3><a href="https://github.com/Dhruv-Mishra-dm/hauntproof">Hauntproof</a> · <a href="https://dhruv-mishra-dm.github.io/hauntproof/">try it live</a></h3>
<p>Finds Home Assistant automations that fight each other through the room, and replays the shortest sequence that breaks a house rule. Runs in the browser with no language model. Built with a team of three for Kiroween 2026.</p>
<p><code>TypeScript</code> <code>model checking</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Dhruv-Mishra-dm/VISIONGUARD---SAFETYBAND-"><img src="./assets/proj-safetyband.jpg" width="100%" alt="SAFETYBAND title card"></a>
<h3><a href="https://github.com/Dhruv-Mishra-dm/VISIONGUARD---SAFETYBAND-">SAFETYBAND</a></h3>
<p>A wearable for people caught in a disaster: SOS by SMS with GPS, fall detection, and a LoRa beacon when there's no mobile network. National finalist at Hacksagon 2026 with Team VISIONGUARDS.</p>
<p><code>ESP32</code> <code>C++</code> <code>LoRa</code></p>
</td>
</tr>
</table>

## Open source

Three pull requests: one merged, two still open. Two fix bugs in [ListenBrainz](https://listenbrainz.org/), MetaBrainz's open-source music project. The third corrects the docs of [fullstack-audit](https://github.com/Kuldeeep18/fullstack-audit-skill), which looks for security holes in web apps.

- [ListenBrainz #4233](https://github.com/metabrainz/listenbrainz-server/pull/4233): the API returned song IDs it never saved, so feedback on those songs lost its details. I found it while testing the other fix.
- [ListenBrainz #4166](https://github.com/metabrainz/listenbrainz-server/pull/4166): a null JSON body causes a 500 error. The fix is one shared check, used in 12 backend files, that returns a 400 instead.
- [fullstack-audit #189](https://github.com/Kuldeeep18/fullstack-audit-skill/pull/189), merged: the docs left out ASP.NET Core, which the tool supports, and listed category names its scanner doesn't use.

## In progress

**Sarthi** · Python, llama.cpp, Groq · private while I build it<br>
A voice assistant for Windows that runs a 4B model on my own GPU. Conversation, memory and PC control run locally, and the cloud mostly gets coding requests. It controls the PC only through a small set of typed, validated tools, never a shell, and screen text, files and memories stay off the cloud by default. It takes voice commands in English, Hindi and Hinglish. On written test prompts it picked the right tool in 266 of 280 runs (70 prompts, four times each), and memory recall@3 is 96.7% on 30 test facts.

## Claims, tested

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pytest-dark.svg">
  <img src="./assets/pytest-light.svg" width="100%" alt="pytest claims: four claims from my projects pass. The fifth, that a high ROC-AUC means few false alarms, failed at 39% false positives and became my research paper.">
</picture>

<sub>One claim from each project. The failing one, a 0.95 ROC-AUC that still flagged 39% of normal traffic, became my research paper on UNSW-NB15. It's with my faculty guide for review.</sub>

## Stack

<img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,react,nodejs,express,mongodb,js,ts,cpp,arduino,unity,cs,java,git&perline=16" alt="Python, PyTorch, scikit-learn, FastAPI, React, Node.js, Express, MongoDB, JavaScript, TypeScript, C++, Arduino, Unity, C#, Java, Git" />

## Experience

**DataAnnotation** · AI training, freelance, since March 2026, with 90+ tasks done. I review AI-generated code and rank model answers against detailed rubrics, and the rankings become preference data for RLHF.<br>
**Medicaps University** · Student Placement Coordinator for the CSE (AI) batch of 2027, and head of the management team at the Advanced Studies Club.

<details>
<summary><b>Hackathons</b></summary>
<br>

- Hacksagon 2026, ABV-IIITM Gwalior: national finalist with SAFETYBAND, out of more than 2,100 teams
- Smart India Hackathon 2026: two security problem statements, forecasting multi-stage network attacks and tracing leaked encrypted documents with post-quantum cryptography
- Bharatiya Antariksh Hackathon 2026 (ISRO): led Team SUTRA on occlusion-robust road extraction for urban mobility during monsoons
- Kiroween 2026: Hauntproof, with a team of three
- Also took part in Agnitia 2026 (36 hours), Adobe University Hackathon 2026 and Product Verse

</details>
