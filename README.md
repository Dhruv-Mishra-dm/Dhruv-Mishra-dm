<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <img src="./assets/banner-light.png" width="100%" alt="I build software and ML systems, and test them before I trust them.">
</picture>

# Dhruv Mishra

### AI engineering · Software development · B.Tech CSE (AI) at Medicaps University

<p>I build LLM apps and ML systems, and I check that they do what they're supposed to before I trust them.</p>

<p>
<a href="https://www.linkedin.com/in/dhruv-mishra-8008dm/">LinkedIn</a>
&nbsp;·&nbsp;
<a href="https://github.com/Dhruv-Mishra-dm?tab=repositories">Repositories</a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=2BA3B0&center=true&vCenter=true&width=640&lines=Building+LLM+apps+with+Python+and+FastAPI;Testing+ML+models+outside+the+benchmark;Shipping+full-stack+apps+with+React+and+Node.js" alt="Building LLM apps with Python and FastAPI. Testing ML models outside the benchmark. Shipping full-stack apps with React and Node.js." />

</div>

## About me

I'm a third-year B.Tech Computer Science and Engineering (AI) student in Indore, working towards AI engineering. Most of what I build sits around a model: getting useful output from an LLM, checking it against something real, and keeping a person in the loop where it matters.

The habit I care about most is testing my own claims. Ledger won't publish a task until someone approves it. My research paper started because a good ROC-AUC score was hiding a 39% false-positive rate. IMovies has a test where 20 customers race for one seat.

## What I build

```text
LLM applications     → Python, FastAPI, Gemini and OpenAI-compatible APIs, schema-checked output
ML evaluation        → scikit-learn, PyTorch, pandas, controlled experiments
Full-stack software  → React, Node.js, Express, MongoDB, Socket.IO
Embedded and IoT     → ESP32, GPS, GSM, LoRa
```

## Selected work

### [Ledger](https://github.com/Dhruv-Mishra-dm/ledger-meeting-execution)

Meeting transcripts in, decisions and tasks out. An LLM pulls out decisions, owners and deadlines along with the transcript lines that support them. A per-project memory flags when a new meeting contradicts an earlier decision, and nothing goes to GitHub Issues until a person approves it. A deterministic engine takes over when no model is configured, and the backend has 61 tests.

### [IMovies](https://github.com/Dhruv-Mishra-dm/IMovies)

Cinema seat booking where two people can click the same seat at the same moment and only one of them gets it. Seats are held for ten minutes, payments are simulated, and refunds happen exactly once. The server enforces all of this with transactions, unique indexes and idempotency keys, and every browser's seat map updates live over Socket.IO. About 190 backend tests.

### [SAFETYBAND](https://github.com/Dhruv-Mishra-dm/VISIONGUARD---SAFETYBAND-)

An ESP32 wearable for people caught in a disaster. It sends an SOS by SMS with GPS location, detects falls with an MPU6050, and switches to a LoRa beacon when there's no mobile network. National finalist at Hacksagon 2026 with Team VISIONGUARDS.

### Research: intrusion detection on UNSW-NB15

Same model, same threshold, same benchmark: a logistic-regression detector flagged 39% of normal traffic when trained on one file and 3.9% when trained on the other, while ROC-AUC stayed above 0.95 both ways. The paper traces the gap to where the normal training traffic came from. It's with my faculty guide for review.

### FlameLine

A fire-safety training simulator in Unity and C#, where spraying water on a live electrical panel fails your run. It's an early desktop prototype.

## Experience

<table>
<tr>
<td width="50%" valign="top">

### DataAnnotation

AI training, freelance, since March 2026. I review AI-generated code and rank model answers against detailed rubrics, and the rankings become preference data for RLHF.

</td>
<td width="50%" valign="top">

### Medicaps University

Student Placement Coordinator for the CSE (AI) batch of 2028, and head of the management team at the Advanced Studies Club.

</td>
</tr>
</table>

## Hackathons

- Hacksagon 2026, ABV-IIITM Gwalior: national finalist with SAFETYBAND, out of more than 2,100 teams
- Smart India Hackathon 2026: two security problem statements, forecasting multi-stage network attacks and tracing leaked encrypted documents with post-quantum cryptography
- Bharatiya Antariksh Hackathon 2026 (ISRO): led Team SUTRA on occlusion-robust road extraction for urban mobility during monsoons
- Also took part in Agnitia 2026 (36 hours), Adobe University Hackathon 2026 and Product Verse

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,react,nodejs,express,mongodb,js,ts,cpp,arduino,unity,cs,java,git&perline=8" alt="Python, PyTorch, scikit-learn, FastAPI, React, Node.js, Express, MongoDB, JavaScript, TypeScript, C++, Arduino, Unity, C#, Java, Git" />

</div>

## Right now

I'm looking for AI or ML engineering internships, and I'm open to software development roles too. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/dhruv-mishra-8008dm/).
