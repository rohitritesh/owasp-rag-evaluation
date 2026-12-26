# Cybersecurity RAG on the OWASP Top 10

A question-answering assistant for security practitioners. It finds relevant passages in the OWASP Top 10 (2021) and writes three short guidelines, each with a citation. Everything runs locally with open models.

The main goal was to **test** the system, not only to build it.

![Architecture](figures/architecture.png)

## Results

Mean scores over 30 practitioner questions, from 0 to 1:

| Retrieval method | Context relevance | Answer relevance | Faithfulness |
|---|---|---|---|
| **Dense (meaning-based)** | **0.77** | **0.89** | **0.88** |
| Hybrid | 0.70 | 0.88 | 0.87 |
| Sparse (BM25 keywords) | 0.66 | 0.84 | 0.79 |

I expected hybrid search to win. It did not, because keyword matches pulled in passages that shared a word but not the topic.

![Scores by method](figures/mean_metric_scores_by_retrieval_method.png)

## How it works

1. Split the ten OWASP risk files into overlapping passages.
2. Index them with FAISS (`nomic-embed-text` embeddings) and BM25.
3. Retrieve the top three passages for a question.
4. Generate three cited guidelines with Phi-4-mini through Ollama.
5. Score each answer with my own implementation of three RAGAS metrics.

## Limitations

- The same small local model writes and scores the answers, so use the scores to compare methods, not as absolute quality.
- Thirty questions is a small test set.
- The knowledge base is one standard from 2021.
- A qualified person should review the output before acting on it.

## Run it

```bash
git clone https://github.com/rohitritesh/owasp-rag-evaluation.git
cd owasp-rag-evaluation
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
git clone --depth 1 https://github.com/OWASP/Top10.git
ollama pull MHKetbi/Unsloth-Phi-4-mini-instruct:q8_0
ollama pull nomic-embed-text
jupyter lab owasp_rag_evaluation.ipynb
```

## References

- [OWASP Top 10](https://github.com/OWASP/Top10), by the OWASP Foundation
- Es et al. (2024), *RAGAS: Automated Evaluation of Retrieval Augmented Generation*

Built by Rohit Ritesh Maini.
