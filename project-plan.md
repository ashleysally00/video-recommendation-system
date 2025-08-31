## Project Brief

Prime Video gives recommendations in many places on its GUI: the home page, carousels, search results, detail pages, continue-watching, and kids’ sections.  

User activity can be observed through:  
- Impressions  
- Clicks and plays  
- Watch-time  
- Follow-up suggestions  

Key metrics:  
- CTR  
- Play-through  
- Completion rate  
- Diversity (intra-list similarity)  
- Catalog coverage  
- Novelty  
- Latency  

Weak spots may include:  
- Buried cold-start titles  
- Overly lexical search  
- Profile leakage between kids and household accounts  

---

This project experiments with alternate ways to build the pipeline:  
- **Candidate generation**: co-view graphs, session models, multimodal embeddings of metadata (plots, transcripts, cast, artwork)  
- **Ranking**: multi-objective model balancing short-term intent, long-term satisfaction, and diversity; context features (time, device, household profile)  
- **Decisioning**: lightweight bandits for exploration, surfacing fresh or niche titles  
- **Search**: blend lexical and semantic retrieval with recency, popularity, and disambiguation  

---

Evaluation strategy:  
- Offline replay to compare baseline vs. new rankers  
- Ablation tests to measure effect of recall sources and diversity constraints  
- Notebook interface to render rows in a “live-like” format  

Guardrails:  
- Latency budgets  
- Privacy protections (no raw PII)  
- Fairness checks for smaller catalogs/regions  
- Rollback criteria  

---

Tools:  
- **Google Sheets** for daily task and metric tracking  
- **GitHub** for structured logs, design notes, and results  

---

This project will also test for patterns such as:  
- Popularity bias  
- Franchise bundling  
- New-release boosts  
- Limited diversity  

and explore whether alternate approaches can improve recommendations in ways that benefit both the platform and the user.  



## Tracker

| Task/Experiment                 | Description/Notes                                                                 | Status       | Owner  | Start Date | End Date | Metrics/Signals Observed         | Hypothesis                                                                 | Outcome/Result | Next Step |
|---------------------------------|-----------------------------------------------------------------------------------|--------------|--------|------------|----------|----------------------------------|----------------------------------------------------------------------------|----------------|-----------|
| Audit recommendation placements | Map recs on Prime Video UI: home, carousels, search, detail pages                 | Not Started  | Ashley |            |          | N/A                              | Recs skew toward popularity and franchises                                 |                |           |
| Define evaluation metrics       | Select CTR, play-through, completion, diversity, coverage, novelty, latency       | Not Started  | Ashley |            |          | N/A                              | Metrics highlight gaps in current system                                   |                |           |
| Draft initial hypotheses        | Note cold-start issues, popularity dominance, low diversity                       | Not Started  | Ashley |            |          | N/A                              | Expect weak cold-start handling and strong popularity bias                 |                |           |
| Design improved candidate generation | Plan recall: co-view graphs, session models, multimodal embeddings                | Not Started  | Ashley |            |          | Recall coverage, cold-start lift | Embeddings surface new titles and niche content                            |                |           |
| Design improved ranking approach | Plan ranker: optimize CTR, retention, diversity                                  | Not Started  | Ashley |            |          | CTR, retention proxy, diversity  | Multi-objective ranking improves satisfaction beyond CTR                   |                |           |
