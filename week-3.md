## 9.JM Smoothing
* The method is to add a univariate model to the dual model. Linearly interpolate the binary model and the unary model:
>  αD is a constant parameter λ

* Ranking score

* Features
> 1. Only one parameter to set/tune 
> 1. proportional to the term frequency
> 1. inversely proportional to the collection frequency

## 10.Dirichlet Smoothing

* D(w) represents the number of words w in document D, and |D| represents the total number of words in document D, that is, the document length. m is a sampling parameter, and p represents the prior probability of word w. MD is the final unary language model, and P(w|MD) represents the probability that the unary language model MD produces the word w. Usually p = P(w|C). The following formula is obtained:


* It means adding m words to each document D, where m is sampled from P(w|C). P(w|C) is the probability of word w estimated from the corpus.


* Dirichlet smoothing is a special form of linear interpolation smoothing. The parameter λ in linear interpolation smoothing is fixed, while the parameter λ in Dirichlet smoothing is a function of the document, which changes according to the document:


* Where D(w) = P(w|D)*|D|. Obviously when m is fixed, the larger the |D|, the smaller the λ, the more the MD is affected by P(w|D), the more you believe the probability P(w|D) obtained in the document D. The smaller the |D|, the larger the λ, the more the MD is affected by P(w|C), the more confident the prior probability P(w|C).

## 11.Discriminative Models
* All of the probabilistic retrieval models presented so far fall into the category of generative models
* so what is Discriminative Models?
> A discriminative model estimates the probability of belonging to a class directly from the observed features of the document based on the training data
Advantages:
> 1. Generative models perform well with low numbers of training examples
> 1. Discriminative models usually have the advantage given enough training data
> 1. Can also easily incorporate many features
