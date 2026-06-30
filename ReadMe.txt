# NLP Coursework 2 — Topic Modelling on Guardian News Articles

This project applies two topic modelling algorithms — **LDA** and **BERTopic** — to a corpus of 1,880 Guardian newspaper articles collected via the Guardian Open Platform API. It was produced as part of the Natural Language Processing (Level 7) module at the University of Salford.

---

## Project Structure

```
task2/
├── topic_modelling.ipynb         
├── topic_modelling_colab.ipynb   
├── guardian_articles.csv         
├── articles_with_topics.csv       
├── requirements.txt               
│
├── theguardian/                  
│
├── lda/                          
│   ├── fig_coherence_k.png       
│   ├── fig_lda_wordclouds.png     
│   ├── fig_lda_top_words.png     
│   ├── fig_lda_section.png       
│   ├── lda_model.gensim           
│   └── lda_interactive.html      
│
├── bertopic/                      
│   ├── bertopic_barchart.html
│   ├── bertopic_intertopic.html
│   └── bertopic_hierarchy.html
│
├── comparison/                    
│   ├── fig_comparison.png         
│   ├── fig_topic_section_heatmap.png
│   └── fig_training_time.png
│
├── fig_data_overview.png          
├── Guardian-API.png              
├── code-api-1.png                
├── code-api-2.png                
│
├── project_report.docx             
```

---

## Setup

### 1. Create a virtual environment and install dependencies

  ```bash
  python -m venv venv

  Activate it:

  - Windows: venv\Scripts\activate
  - macOS/Linux: source venv/bin/activate

  Then install dependencies:

  pip install -r requirements.txt
  ```

> **Note:** BERTopic, sentence-transformers, UMAP, and HDBSCAN can be slow to install. On Google Colab all dependencies install cleanly with no extra steps.

You will also need to download the NLTK stopword list and WordNet lemmatiser on first run — the notebook handles this automatically:

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
```

### 2. Get a Guardian API key

1. Go to **https://open-platform.theguardian.com/access/** and register for a free developer key.
2. Approval is near-instant and the key arrives by email.
3. Paste your key into the `API_KEY` variable at the top of the notebook.

The free tier allows **5,000 calls/day** at up to **50 articles per call**, which is more than enough to collect the full 1,880-article corpus in a single session.

### 3. Run the notebook

Open `topic_modelling.ipynb` in Jupyter (or `topic_modelling_colab.ipynb` on Google Colab) and run all cells top to bottom. On first run the notebook will:

- Auto-download the `theguardian` API client from GitHub
- Collect and cache articles to `guardian_articles.csv` (skipped on subsequent runs if the file already exists)
- Run the full preprocessing pipeline
- Sweep K from 2–20 to find the optimal number of topics
- Train LDA, and BERTopic models
- Generate and save all figures to their respective folders

---

## Data Collection

Articles were collected using the **Guardian Open Platform API** with eight targeted search queries covering distinct thematic domains:

| # | Query |
|---|-------|
| 1 | `climate change environment` |
| 2 | `technology artificial intelligence` |
| 3 | `politics government elections` |
| 4 | `health medicine NHS` |
| 5 | `economics business finance` |
| 6 | `sport football cricket` |
| 7 | `culture arts film music` |
| 8 | `science research discovery` |

- Up to **250 articles per query**, paginated in batches of 50
- Filtered to articles with body text > 200 characters, published **2020–2025**
- Deduplicated by Guardian article ID → **1,880 unique articles**

### Why the Guardian API?

- Returns **full article body text**, not just headlines or snippets
- Covers a genuinely diverse range of sections (47 unique sections in the final corpus)
- Free developer tier — no payment or institutional access required
- Explicitly licensed for non-commercial and research use
- Not mentioned in the assignment brief, so this is a genuinely novel data source

---

## Models

| Model | Library | Input | K | Train time (local) |
|-------|---------|-------|---|--------------------|
| LDA | Gensim 4.3.1 | Bag-of-Words | 8 | 70.6s |
| BERTopic | BERTopic 0.15+ | Sentence embeddings (all-MiniLM-L6-v2) | Auto | 74.5s |

### Results summary

| Metric | LDA | BERTopic |
|--------|-----|----------|
| c_v Coherence | 0.568 | 0.679 |
| Topic Diversity | 0.720 | 0.907 |
| Perplexity | 293.79 | — |
| Silhouette Score | — | 0.316 |
| Outlier docs | — | ~370 (19.7%) |

---

## Reproducibility

- All random seeds are fixed at `random_state=42`
- Package versions are pinned in `requirements.txt`
- The Guardian API client is auto-downloaded on first run — no manual installation needed
- The article CSV is cached locally so the API is only called once
