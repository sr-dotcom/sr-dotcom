<!--
  GitHub Profile README — sr-dotcom
  Palette: GitHub-native dark
    bg #0D1117 · card #161B22 · border #30363D
    title #58A6FF · accent #3FB950 · text #C9D1D9 · muted #8B949E
  All SVG widgets pass hex colors to match.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:1F2937&height=180&section=header&text=Naga%20Sathwik%20Reddy%20Gona&fontSize=38&fontColor=58A6FF&fontAlignY=38&desc=Data%20Science%20%C2%B7%20Machine%20Learning%20%C2%B7%20Applied%20AI&descSize=16&descAlignY=60&descAlign=50" alt="header" />

<a href="https://github.com/sr-dotcom">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&size=22&duration=3500&pause=900&color=58A6FF&center=true&vCenter=true&width=640&lines=MS+DSBA+%E2%80%94+UNC+Charlotte;Building%2C+learning%2C+and+shipping+in+the+open;Open+to+Data%2C+ML%2C+AI%2C+and+Analytics+roles" alt="typing" />
</a>

<br/>

<a href="https://www.linkedin.com/in/naga-sathwik-reddy-gona/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:sathwickreddy2@gmail.com">
  <img src="https://img.shields.io/badge/Email-58A6FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<img src="https://komarev.com/ghpvc/?username=sr-dotcom&color=58A6FF&style=for-the-badge&label=Profile+Views" alt="views" />

</div>

---

### About

I build applied data, ML, and AI systems end-to-end — from problem framing to retrieval pipelines, classical ML, evaluation, and self-hosted deployment.

MS in Data Science & Business Analytics at UNC Charlotte (May 2026). I work across Python, FastAPI, Next.js, and the modern LLM stack — citation-grounded RAG, structured evaluation (RAGAS, golden suites), explainable ML (XGBoost + SHAP), and dashboards for decision support.

Everything I build runs on infrastructure I own — self-hosted under Cloudflare, Docker-deployed, with CI gates and tests that actually run.

---

### Featured Projects

<table>
  <tr>
    <th align="left">Project</th>
    <th align="left">What it does</th>
    <th align="left">Stack</th>
  </tr>
  <tr>
    <td><a href="https://github.com/sr-dotcom/policy-rag-assistant"><b>policy-rag-assistant</b></a></td>
    <td>Citation-grounded LLM assistant for UNC Charlotte academic policy — refuses out-of-scope queries, traces every claim to a source, RAGAS-evaluated, 359 unit tests, golden suite + retrieval evaluation.</td>
    <td>FastAPI · Claude Sonnet · ChromaDB · BM25 + RRF · Docker · Cloudflare Tunnel</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sr-dotcom/bowtie-risk-analytics-oilgas"><b>bowtie-risk-analytics-oilgas</b></a></td>
    <td>ML system predicting safety-barrier failure in oil & gas incidents — cascading XGBoost with SHAP explanations, hybrid RAG over BSEE and CSB investigation reports.</td>
    <td>FastAPI · Next.js · XGBoost · SHAP · SentenceTransformers · FAISS</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sr-dotcom/aum-revenue-liquidity-planning-dashboard"><b>aum-revenue-liquidity-planning-dashboard</b></a></td>
    <td>Revenue forecasting and liquidity-risk planning for a simulated manufacturer — what-if scenarios, cash-flow simulation, working-capital metrics (DSO, DIO, DPO).</td>
    <td>Streamlit · scikit-learn · Pandas · FRED macro data</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sr-dotcom/roadrisk-ai"><b>roadrisk-ai</b></a></td>
    <td>Traffic accident risk classifier with live weather and geolocation — interactive map, location-aware time, color-coded risk gauge.</td>
    <td>Streamlit · Random Forest · Open-Meteo · Photon / Nominatim</td>
  </tr>
</table>

---

### Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,fastapi,nextjs,react,docker,sklearn,postgres,git,vscode&theme=dark" alt="stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/RAG-58A6FF?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/RAGAS-3FB950?style=flat-square" alt="RAGAS" />
  <img src="https://img.shields.io/badge/XGBoost-EB6C2D?style=flat-square" alt="XGBoost" />
  <img src="https://img.shields.io/badge/SHAP-9C7CF4?style=flat-square" alt="SHAP" />
  <img src="https://img.shields.io/badge/ChromaDB-FFB300?style=flat-square" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Tableau-1F77B4?style=flat-square&logo=tableau&logoColor=white" alt="Tableau" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
</p>

---

### How My Stack Connects

```mermaid
flowchart LR
    classDef src   fill:#0D1117,stroke:#30363D,color:#C9D1D9
    classDef build fill:#161B22,stroke:#58A6FF,color:#58A6FF
    classDef ship  fill:#161B22,stroke:#3FB950,color:#3FB950

    A["Python · TypeScript"]:::src --> B["FastAPI · Next.js · Streamlit"]:::build
    B --> C["scikit-learn · XGBoost · SHAP"]:::build
    B --> D["ChromaDB · Claude · BM25 + RRF"]:::build
    C --> E["Docker · Cloudflare Tunnel · Ubuntu 24.04"]:::ship
    D --> E
```

---

### GitHub Activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=sr-dotcom&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&icon_color=3FB950&count_private=true&include_all_commits=true" alt="stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sr-dotcom&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&langs_count=8" alt="top-langs" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=sr-dotcom&bg_color=0D1117&color=58A6FF&line=3FB950&point=C9D1D9&area=true&area_color=58A6FF&hide_border=true&custom_title=Contribution+Activity" alt="activity-graph" />
</p>

---

### Education

<details>
<summary><b>MS in Data Science & Business Analytics — UNC Charlotte (Aug 2024 – May 2026)</b></summary>

<br/>

Applied work across LLM systems, machine learning, BI, decision modeling, and project practicum.

**Relevant coursework:** Applications of Large Language Models · Applied Machine Learning · Database Systems for Data Scientists · Business Intelligence and Analytics · Visual Analytics and Storytelling · Data Mining · Decision Modeling and Analysis · Advanced Business Analytics · Strategic Business Analytics · Supply Chain Management · DSBA Project Practicum.

</details>

---

### Currently

- Polishing `policy-rag-assistant` and `bowtie-risk-analytics-oilgas` toward recruiter-grade documentation, evaluation, and deployment.
- Open to **full-time roles** in Data Science, ML Engineering, Applied AI, Analytics Engineering, and BI — starting on F1 OPT (July 6, 2026).
- Best way to reach me: **[LinkedIn](https://www.linkedin.com/in/naga-sathwik-reddy-gona/)** or **[email](mailto:sathwickreddy2@gmail.com)**.

<br/>

<div align="center">
  <sub>Built in the open. Shipped on infrastructure I own.</sub>
</div>
