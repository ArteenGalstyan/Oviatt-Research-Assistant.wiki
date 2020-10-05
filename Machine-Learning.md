# Machine Learning Implementation

## Introduction to Machine Learning

> The information for the intro is from an article called [ML: An Introduction](https://towardsdatascience.com/machine-learning-an-introduction-23b84d51e6d0#8316) by Gavin Edwards. I found that it gives a clear and simple explanation for machine learning concepts and terminology.

_So what is machine learning?_

Machine Learning (ML) is the process of using data to train an algorithm in order to produce a model that can make its own decisions when provided with new information.

There are different approaches to machine learning that mainly deal with how the ML model is built. But before we get into the different ML approaches, I'm gonna mention a few key terms that get tossed around a lot.

---

### Terminology

- **Model:** The result of training the machine learning algorithm. After training, the model should behave as intended and should produce good results, although further tuning could be introduced.

- **Machine Learning Algorithm:** The algorithm used to build the machine learning model. There a three main types of machine learning algorithms:
  - Supervised Learning
  - Unsupervised Learning
  - Reinforcement Learning

> I'll talk about this in more detail and I'll show examples of them later. Just know that these algorithms are mostly already defined and our job is to pick the right one that suits our needs.

- **Dataset:** Self-explanatory, this is the set of data that the machine learning algorithm uses to train and build the model.

---

### Machine Learning Algorithms

- **Supervised Learning:** Supervised learning is used for mapping between a set of labelled data. The algorithm is given expected inputs and desired outputs, then the model learns what rules to use to make future predictions. Examples of supervised learning algorithms include: regression, decision trees, K-nearest neighbors, etc.

- **Unsupervised Learning:** Unsupervised learning is used for clustering data into subgroups. Unlike supervised learning, the algorithm is only given input data and zero output data. The model learns to find hidden patterns within the dataset that it will use for grouping things together. Examples of unsupervised learning algorithms include: K-means clustering, Apriori algorithm, etc.

- **Reinforcement Learning:** Reinforcement learning is used to train a model to make specific decisions using a reward system. The algorithm is given positive or negative feedback in order reinforce desired actions and behaviors. The model strives for the highest reward and changes its decisions accordingly. These algorithms are good for environments that have a lot of data for the model to sift through. Examples include: Markov Decision Process, Q-Learning, etc.

Here are some links to the **_specific learning algorithms_** that also include sample code or pseudocode:

- [Commonly Used Machine Learning Algorithms (mostly supervised and unsupervised)](https://www.analyticsvidhya.com/blog/2017/09/common-machine-learning-algorithms/)
- [Introduction to Various RL Algorithms](https://towardsdatascience.com/introduction-to-various-reinforcement-learning-algorithms-i-q-learning-sarsa-dqn-ddpg-72a5e0cb6287)
- [Markov Decision Processes](https://towardsdatascience.com/reinforcement-learning-demystified-markov-decision-processes-part-1-bf00dda41690)

---

## ML in Search Engines

I found a pretty interesting presentation done by some engineers from Verizon who talk about integrating ML into their search engine server [Lucene/Solr](https://lucene.apache.org/). The presentation has some really helpful diagrams about the search engine stack, the machine learning pipeline, and the machine learning stack. Here are the links to the presentation:

- [Youtube Video](https://www.youtube.com/watch?v=i4Y1DaPmBT4&ab_channel=Lucidworks)
- [Presentation Slides](https://files.speakerdeck.com/presentations/e82103ab72ef4de280b0b96ce4e66ef5/Rev_2015_hu_delgado_final.pdf)
- [Diana Hu's Github](https://github.com/sdhu/elasticsearch-prediction)

There's also a nice article about [how search engines use machine learning](https://www.searchenginejournal.com/how-search-engines-use-machine-learning/224451/#close). Some terms to note: **SEO**(Search Engine Optimization) and **SERP**(Search Engine Results Page)

---

## Getting Started

Google has a great [crash course on machine learning](https://developers.google.com/machine-learning/crash-course) that includes programming exercises in python for TensorFlow. (The crash course uses supervised ML)

They also have courses for [Clustering](https://developers.google.com/machine-learning/clustering), [Recommender Systems](https://developers.google.com/machine-learning/recommendation), and [Testing/Debugging](https://developers.google.com/machine-learning/testing-debugging) that we could possibly use in the future.

---

## Impementation

ML features we could use for our project:

- Clustering: This is good for grouping articles by subject or relevance
- Recommender systems: Used for making new suggestions based on user input
- Contextual Pre-filtering: We could integrate user information and input to return unique results that are well-suited for the user

---

Other things to look at:

- [Interpretable Machine Learning Online Book](https://christophm.github.io/interpretable-ml-book/index.html)
- [Reinforcement Learning PDF Book](http://incompleteideas.net/book/RLbook2020.pdf)

---

 Recommendation Systems:

  - Candidate Generation -> Apiori -> Frequent Pattern Matching tree, cosine similarity, dot product of vectors
  - Scoring
  - Re-ranking
 
 [Contextual aware recommendation systems](http://ceur-ws.org/Vol-791/paper3.pdf)
