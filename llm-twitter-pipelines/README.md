# LLM Twitter Pipelines

Two notebooks that use large language models on a MongoDB collection of tweets.

| Notebook | What it does |
|---|---|
| [`twitter_rag_chatbot.ipynb`](twitter_rag_chatbot.ipynb) | Creates OpenAI embeddings (`text-embedding-3-small`) for each tweet, builds a **MongoDB Atlas Vector Search** index, and runs a **retrieval-augmented generation (RAG)** chatbot that answers questions using only the most relevant tweets |
| [`twitter_llm_analysis.ipynb`](twitter_llm_analysis.ipynb) | Uses GPT-4o to label sentiment, detect emotion, extract people and organizations, translate, and summarize tweets in batches, writing each result back to the database |

**How the RAG pipeline works:**
```
question → embed → vector search (top matching tweets) → GPT-4o answers using only those tweets
```

**Stack:** Python, MongoDB Atlas, OpenAI API, AWS Secrets Manager

*Built from IA 340 course tutorials (adapted from [LBSocial](https://www.lbsocial.net)).*
