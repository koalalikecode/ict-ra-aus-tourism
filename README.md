### Data
- Input and intermediate data are stored in the following folder:
  - [Google Drive folder](https://drive.google.com/drive/folders/1np378IO0i15xREBf7sGnyIhF1KwnlvoF?usp=sharing)
- Download the data and update paths at the top of each notebook if needed.

### Execution Order
1) `1_find_topic_terms.ipynb` — Identify and normalize the initial set of terms/topics.
2) `2_topic_modelling_ICT_RA_bertopic.ipynb` — Topic modeling with BERTopic (embeddings + UMAP + HDBSCAN).
3) `3_topic_modelling_v2.ipynb` — Alternative/second iteration of topic modeling adjustments.
4) `4_build_interrelationships.ipynb` — Build relationships/graph between topics, terms, and quotes.
5) `5_split_quote_containing_terms.ipynb` — Split quotes that contain the target terms.

Optional data-processing notebooks:
- `dataprocess_terms-freq-analysis.ipynb` — Term frequency analysis.
- `dataprocess_process_level_info.ipynb` — Processing and aggregation at process/step level.