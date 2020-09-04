## 10.Beyond binary relevance
 Usually the documents we judge are relevant or irrelevant(like Precision, Recall, AP, RR),they all assumed binary relevance.
>  Other measures exists that use graded relevance and often based on the gain-discount framework: **ERR, INST**
* Multidimensional Relevance
> topicality is not the only factor that affects user relevance
* uRBP
> Define evaluation measures that account for multidimensional relevance, within the gain-discount framework

1. r:relevance label
1. u:understandability label
1. p:The probability p of RBP

## 11.The Crafield/TREC paradigm
What? Formalise a way to experimentally evaluate IR systems
* Predicates the development of test collections to measure IR effectiveness(why?)
> 1. A set of queries: sufficiently large & representative
> 1. A set of documents: large & representative
> 1. A set of relevance assessments for query-doc pairs

The example:

so obtaining relevance assessments is an expensive, time-consuming process
* TREC judgments
> 1. depend on task being evaluated
> 1. Early collections had binary assessments; recent ones are graded
> 1. agreement good because of “narrative”

* trec_eval tool
> One of many IR evaluation measures

## 12.Pooling in IR
Exhaustive assessments for all documents in a collection is not practical,so we need pooling.（still incomplete）
* Step
> 1.  top k results (for TREC, k varied between 50 and 200) from the rankings obtained by different search engines (or retrieval algorithms) 
are merged into a pool
> 1. duplicates are removed
> 1. documents are presented in some random order to the relevance judges

## 13.Tuning
* Many techniques used to find optimal parameter values given training data
> standard problem in machine learning
* In IR, often explore the space of possible parameter values by brute force
> requires large number of retrieval runs with small variations in parameter values (parameter sweep)
* Optimization functions attempt to cut the (parameter) search space to find an “optimal” solution

