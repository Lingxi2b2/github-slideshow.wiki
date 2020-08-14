## Stemming：
1. What is stemming?：Every word has many variants, such as verbs, past tense, nouns, gerunds, singular, plural, etc. Stemming is to restore various forms of words to their own stems. For example, eat has **eating, eaten, ate, eats, eatings** and so on. After stemming, these words should all become **eat**.

> **Q:Stemming impacts retrieval effectiveness to different levels. depending upon (among others): language of the text, stemming algorithm,true or false?**

>   A:True,because **Stemming Generally a small but significant effectiveness improvement** ---can be crucial for some languages

2. Two basic types:**Dictionary-based** (Use a set of rules to extract words)and **Algorithmic**(Extract words by viewing the dictionary mapping configuration)

      >  ### Advantages of algorithmic stemmers:
>              1.a small amount of configuration, out-of-the-box use and good results;
>              2.Use a small amount of memory;
>              3.The processing speed is much faster than dictionary stemmers;

3.**Porter Stemmer**:The process of removing more common morphology and variable endings from English words
     Consists of a series of rules designed to remove the longest possible suffix at each step
     Produces stems not words

4.A subset of the algorithmical stemmers is **statistical stemmers**:
> Advantage: language-independent, so can be employed without any prior knowledge of the language

> **Q:`1.To what category of stemming approaches does the Porter Stemmer belong to?**
     **2.And the Krovetz stemmer?The Krovetz stemmer is a statistical stemmer: it uses the statistics of word occurrence to decide on stemming,true or false?**

>   A: 1.Algorithmic （[https://blog.csdn.net/sinat_26745777/article/details/105862652](https://blog.csdn.net/sinat_26745777/article/details/105862652)）
     2.false,it use a mix of algorithm and dictionary.

> **Q:1.Steamming may increase the number of relevant documents retrieved(recall),true or false?**

>   A: Ture, decrease the quality of the results and the quality of the results.

***
## Indexing:
1.Process:
  1. Some files to be indexed;
  2. The indexed file undergoes grammatical analysis and language processing to form a series of words (Term)(usually **inverted**
**index**);
  3. Other features, e.g. anchors, last time page was updated, how many pages link to this, etc.(**feature** is an attribute of the document that is expressed numerically)
  4. Define Document Score ------depend on index terms/ quality features
  5. Ranking Function

2.How to work:
### The composition of index：
 * Book index arranged inalphabetical order
 * Each index term is followed by list of pages about the term
 * Inverted index
> ### Inverted index:Generally, there will be many documents in the document collection that contain a certain word, and **each document will record the document number (DocID)**, **the number of times the word appears in the document (TF)**, and where the word appears in the document. Information related to a document is called an inverted index item (Posting). A series of inverted index items containing this word form a list structure, which is an inverted list corresponding to a word.

> **Q:The use of stemming increases indexing and retrieval times.true or false?**

>   A:True,The stemming algorithm is based on the dictionary, it depends on your algorithm, so it will take more time in most cases.

3.Posting with frequency/counts:
> For example:
**(3:1)**, where 3 represents that the document with document number 3 contains this word, and the number 1 represents word frequency information, that is, this word only appears once in document 3

4.Posting with position:
> For example:
**(3,1)**,where 3 means that the document with the document number 3 contains this word, and the number 1 means the position where it appears is 1.








