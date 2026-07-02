<!--
  GitHub Profile README, sr-dotcom
  Design system: GitHub-native dark, self-hosted SVG assets in /assets
    bg #0D1117 / card #161B22 / border #30363D
    blue #58A6FF / green #3FB950 / orange #F0883E / purple #BC8CFF
  All assets are hand-crafted SVGs committed to this repo. No third-party widgets.
-->

<div align="center">
  <img src="assets/hero.svg" alt="Naga Sathwik Reddy Gona. Data Science, Machine Learning, Applied AI." width="100%"/>
</div>

<br/>

I build applied ML and LLM systems end to end: problem framing, retrieval pipelines, classical ML, evaluation, and self-hosted deployment. Everything below runs on infrastructure I own, Docker-deployed behind Cloudflare, with tests and CI gates that actually run.

<br/>

### Featured Projects

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/sr-dotcom/policy-rag-assistant">
        <img src="assets/card-policy-rag.svg" alt="policy-rag-assistant" width="100%"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/sr-dotcom/bowtie-risk-analytics-oilgas">
        <img src="assets/card-bowtie.svg" alt="bowtie-risk-analytics-oilgas" width="100%"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/sr-dotcom/aum-revenue-liquidity-planning-dashboard">
        <img src="assets/card-aum.svg" alt="aum-revenue-liquidity-planning-dashboard" width="100%"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/sr-dotcom/roadrisk-ai">
        <img src="assets/card-roadrisk.svg" alt="roadrisk-ai" width="100%"/>
      </a>
    </td>
  </tr>
</table>

### Open Source

Recent upstream contributions to projects I use.

| Status | Project | Contribution |
|:---|:---|:---|
| <img src="assets/pill-merged.svg" alt="Merged" height="22"/> | [wemake-services/django-modern-rest](https://github.com/wemake-services/django-modern-rest) (1.3k stars) | [Renamed the default OpenAPI title and documented OpenAPIConfig fields](https://github.com/wemake-services/django-modern-rest/pull/1109) |
| <img src="assets/pill-pr.svg" alt="Docs PR" height="22"/> | [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) (15k stars) | [Quickstart clarification: the WebUI runs the agent in-process](https://github.com/nesquena/hermes-webui/pull/5015) |

More in flight. I aim for a couple of focused open source sessions every week.

### Skills

<div align="center">
  <img src="assets/skills.svg" alt="Skills: ML and Modeling, LLM and RAG, Data and BI, Engineering and Deployment" width="100%"/>
</div>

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

### Education

<details>
<summary><b>MS in Data Science &amp; Business Analytics, UNC Charlotte (Aug 2024 to May 2026)</b></summary>

<br/>

Applied work across LLM systems, machine learning, BI, decision modeling, and project practicum.

**Relevant coursework:** Applications of Large Language Models · Applied Machine Learning · Database Systems for Data Scientists · Business Intelligence and Analytics · Visual Analytics and Storytelling · Data Mining · Decision Modeling and Analysis · Advanced Business Analytics · Strategic Business Analytics · Supply Chain Management · DSBA Project Practicum.

</details>

### Currently

- Contributing upstream to DS and ML tooling I use, a couple of sessions each week.
- Polishing `policy-rag-assistant` and `bowtie-risk-analytics-oilgas` toward recruiter-grade documentation, evaluation, and deployment.
- Open to **full time roles** in Data Science, ML Engineering, Applied AI, Analytics Engineering, and BI.

<br/>

<div align="center">
  <a href="https://www.linkedin.com/in/naga-sathwik-reddy-gona/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="40"/></a>
  &nbsp;&nbsp;
  <a href="mailto:sathwickreddy2@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="40"/></a>
  <br/><br/>
  <sub>Built in the open. Shipped on infrastructure I own.</sub>
</div>
