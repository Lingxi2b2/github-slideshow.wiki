# 4.Listwise LTR
Approach: Train a model using a list of documents 
* It uses all search result lists corresponding to each Query as a training example
* According to the training example, the best scoring function F is obtained, corresponding to the new query, each document is scored by the score F, and then sorted from high to low, that is, the final ranking result directly considers the overall sequence and targets the ranking evaluation indicators (such as MAP, NDCG) for optimization
* Main algorithms: ListNet, AdaRank, SoftRank, LambdaRank, LambdaMART, etc.
* LambdaMART is an improvement of RankNet and LambdaRank, the champion model in Yahoo Learning Ranking Challenge
## Listwise LTR Challenges
* Directly optimizing some metrics is hard
* Two common strategies in listwise approaches: 
1. Find another metric that is intuitive and easy to optimize
2. Directly optimize ranking evaluation metrics, with approximation 
## Process:

All query documents corresponding to qid=10 are trained as an instance, that is, a query and all corresponding search result scores are used as an instance for training; after training a final score function F, a new query in the test test set, function F scores each document, and then sorts it in the order of the score from high to low, which is the result of the corresponding search.
## Direct Optimisation of a Metric in Listwise LTR
* It would be natural to directly optimise the metric of interest( it may be difficult to do),Some metrics are not continuous or differentiable.Example: Metrics that depend upon rank position
* Simpler possibilities:
1. Optimize an approximation of the metric 
2. Bound the objective function 
3. Optimize the objective function directly (a good result is not guaranteed) 

# 6.Summary
## Three approaches for training:
* Pointwise
> * Training data is a document class or score
> * Accurate score ≠ accurate ranking
> * Position information ignored
* Pairwise
> * Training data is a preference among a pair of documents 
> * Accurate preference ≠ accurate ranking
> * Position information ignored
* Listwise
> * Training data is a ranking of documents 
> * Hard to directly optimize ranking metrics
## LTR Summary
* Pointwise is the weakest of the three approaches 
* Pairwise and listwise are about equally useful 
> * Relative effectiveness: Listwise ≈ Pairwise > Pointwise 
* Pairwise has an imperfect learning target, but is easy to achieve
> * Minimizes pairwise errors, but we want the best ranking
> * A simpler learning problem with theoretical guarantees 
* Listwise has a perfect learning target, but is harder to achieve
> * Learning target is exactly the same as what we want
> * A harder learning problem 
> * Listwise algorithms may be more effective (eventually), but there are fewer off-the-shelf solutions 
## Limitations of LTR
* Most LTR methods produce linear models over features
* This contrasts with most of the clever ideas of traditional IR,which are nonlinear scalings and combinations (products, etc.) of basic measurements
* At present, ML is good at weighting features, but not as good at coming up with nonlinear scalings
* Much of the LTR literature uses lots of training data
* Research is driven by web companies that have a lot of data
### * Use with caution
> * Start with a small set of high-quality features, then grow it 
> * Need to manually design features carefully 
