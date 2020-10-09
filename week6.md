# 9.Neural Language Models for Search
what is NTLM: Integrating Word Embeddings into TLM(a word is represented by an embedding vector)
so how to compute this?

Compute translation probabilities by measuring cosine similarity between word vectors


## Different:
* NTLM guarantees self-translation probility
* NTLM has relatively higher self-translation probabilitiesthan other methods
* NTLM gives higher probility to syntactic variations of query 

## NTLM Computational Trick
Given a query term, NTLM requires to compute translation probabilities for all words.
* Only compute translation probabilities for words in the document that is scored: those not in the document, would get a p(u|d)=0 anyway
* Only consider top k translations & build fast lookup given a query term to the top k terms.

# 10.BERT for search

1. Question search in the inverted index
2. Search the k nearest neighbor documents of a given query in the semantic space for retrieval