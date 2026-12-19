<div align="center">
  <img src="assets/hero.svg" alt="Naga Sathwik Reddy Gona. AI Engineer. LLM and RAG systems, applied ML, data pipelines." width="100%"/>
</div>

<br/>

**AI engineer, M.S. in Data Science and Business Analytics (UNC Charlotte, May 2026). Open to entry-level AI, machine learning and data engineering jobs anywhere in the U.S.**

I build LLM apps, machine learning systems and data pipelines. I test again before I ship.

### Live now

| System | What it does | Measured |
|:---|:---|:---|
| [Policy RAG Assistant](https://policy.gnsr.dev) ([code](https://github.com/sr-dotcom/policy-rag-assistant)) | Answers university policy questions and cites its sources. Team of two, I was the primary developer | On 48 questions, embedding search found the right document in the top four results about nine times in ten (Recall@4 of 0.90). More than 370 unit tests run on every push |
| [Bowtie Risk Analytics](https://bowtie.gnsr.dev) ([code](https://github.com/sr-dotcom/bowtie-risk-analytics-oilgas)) | Given one failed safety barrier in an oil and gas incident, such as a pressure relief valve, predicts which others are likely to fail. Team of four: two teammates designed the model; I led the project, re-tested the model and deployed the app | AUC 0.763 ± 0.066 over five folds, with no accident report shared between training and test |
| Document OCR pipeline* | Fills eight fields from identity and school documents, every three hours | 430 of 431 scheduled runs succeeded, Oct 26 to Dec 18, 2026 |
| Home-price ETL* | Loads city home prices into Azure SQL every week | Covers the cities of 433 of 452 schools |
| Applicant intake* | Logs new volunteer applicants every 15 minutes, from emails with a verified sender | Live since Dec 6, 2026 |

<sub>* My work as a volunteer AI engineer at an education nonprofit since July 2026. That code is private.</sub>

### Also built

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/sr-dotcom/trade-event-pipeline">
        <img src="assets/card-trade.svg" alt="trade-event-pipeline: 50,000 synthetic trade events through Event Hubs and Databricks, none lost" width="100%"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://doi.org/10.1109/AITest66680.2025.00018">
        <img src="assets/card-paper.svg" alt="IEEE AITest 2025 paper: Hybrid LSTM-Transformer Model for Stock Market Prediction" width="100%"/>
      </a>
    </td>
  </tr>
</table>

### Errors I caught before they went live

- **Bowtie:** our two models scored an AUC of 0.871 and 0.830 on a random split. I re-tested them so that training and test share no accident report. One averaged 0.763, above the 0.70 set beforehand, and was deployed. The other fell to 0.556, so we held it back.
- **Nonprofit data:** 484 codes in a 554-row dataset pointed to the wrong school. Every code existed in the master list, so a simple lookup had passed them all.

### Open source

| Status | Project | Contribution |
|:---|:---|:---|
| <img src="assets/pill-merged.svg" alt="Merged" height="22"/> | [wemake-services/django-modern-rest](https://github.com/wemake-services/django-modern-rest) | [Renamed the default OpenAPI title and documented OpenAPIConfig fields](https://github.com/wemake-services/django-modern-rest/pull/1109) |
| <img src="assets/pill-pr.svg" alt="Docs" height="22"/> | [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | [Quickstart clarification, shipped in v0.51.688](https://github.com/nesquena/hermes-webui/pull/5015) |

### Skills

<div align="center">
  <img src="assets/skills.svg" alt="Skills. Generative AI: LLMs and RAG, prompt engineering, tool calling, hybrid search, Claude API, OpenAI API, ChromaDB, FAISS, RAGAS evaluation. Machine learning: Python (pandas, NumPy), PyTorch, Hugging Face Transformers, NLP, XGBoost, SHAP, scikit-learn, OCR (Tesseract, RapidOCR), model deployment. Data engineering: SQL, ETL pipelines, data quality, PySpark, Databricks, Delta Lake, Event Hubs (Kafka), Azure SQL, MongoDB. Engineering: FastAPI, REST APIs, Docker, Azure Functions, AWS, GitHub Actions (CI/CD), unit testing (pytest), TypeScript (Next.js), JavaScript (Node.js)." width="100%"/>
</div>

### Education

- **M.S., Data Science and Business Analytics**, University of North Carolina at Charlotte, May 2026
- **B.Tech., Computer Science and Engineering**, Maharishi University of Information Technology, June 2024

<details>
<summary>Graduate coursework</summary>

<br/>

Applications of Large Language Models · Applied Machine Learning · Database Systems for Data Scientists · Data Mining · Business Intelligence and Analytics · Visual Analytics and Storytelling · Decision Modeling and Analysis · Advanced Business Analytics · Strategic Business Analytics · Supply Chain Management · DSBA Project Practicum

</details>

### Contact

<div align="center">
  <a href="https://www.linkedin.com/in/naga-sathwik-reddy-gona/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="40"/></a>
  &nbsp;&nbsp;
  <a href="mailto:nagasathwikgona@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="40"/></a>
</div>
