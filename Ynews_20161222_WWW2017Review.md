## 概要
WWW2017 のレビューに関する情報のまとめ。以下の2件のメールを整形して掲載:
- WWW 2017 notification for paper 656
- [WWW 2017] Explanation of the numerical review scores

## WWW 2017 notification for paper 656
Dear Ryusuke Takahama,

We regret to inform you that your submission was not selected for the WWW 2017 conference:

656 : AdaFlock: Adaptive Boosted Generation of Crowd Features for Predictive Modeling

This year we received 966 valid submissions, 33% more than last year.  We were able to accept only 164 of these, representing an accept rate of about 17%. Due to the limited number of available slots in the conference schedule, we had to make difficult decisions and decline many worthy submissions.

The program committee worked very hard to thoroughly review all the submitted papers and to provide action points to improve your paper.  All papers were reviewed by at least three program committee members (and most were reviewed by four or more), and by track chairs (and in some tracks, also by a senior PC member) to oversee discussion amongst the reviewers, and to provide an overall recommendation for the paper.  The reviews for your submission can be found below.  We hope this feedback will be useful to revise your work for future submissions.

Please consider submitting your work to one of these other venues associated with WWW 2017. The majority of these venues have their submission deadlines set on January 8, 2017 (but please double check the individual web sites below):

- Posters: http://www.www2017.com.au/call-for-papers/posters.php
- Demos: http://www.www2017.com.au/call-for-papers/demos.php
- Workshops: http://www2017.com.au/call-for-papers/workshops.php
- Alternate tracks on
    * Cognitive computing: http://www2017.com.au/call-for-papers/cognitive-computing.php
    * Digital learning: http://www2017.com.au/call-for-papers/digital-learning.php
    * Games, simulations and immersive environments: http://www2017.com.au/call-for-papers/games-simulations-and-immersive-environments.php

We very much hope you will be able to attend WWW 2017 in April in Perth, Australia. Further information about the conference can be found at http://www.www2017.com.au/

Best regards,

Eugene Agichtein and Evgeniy Gabrilovich
WWW 2017 Program Co-Chairs


#### ----------------------- REVIEW 1 ---------------------
- PAPER: 656
- TITLE: AdaFlock: Adaptive Boosted Generation of Crowd Features for Predictive Modeling
- AUTHORS: Ryusuke Takahama, Yukino Baba, Nobuyuki Shimizu, Sumio Fujita and Hisashi Kashima
- Originality: 4
- Impact: 2
- Reproducibility: 3
- Overall evaluation: -6

##### ----------- Strong Points -----------
I applaud the authors for taking on the problem of Feature Engineering through Crowds. In principle, crowds hold the pontential for very creative Features through their diversity. The paper proposes a nice improvement over Flock, where an ensemble-learning method (AdaBoost) was adapted for crowds.

##### ----------- Weak Points -----------
Unfortunately, the use of language when explaining how AdaFlock works could be a bit clearer. I had to reread multiple times to understand the detailed approach.

Also, the evaluation yields inconclusive results: It seems like AdaFlock works well for Paintings, but not at all for News articles. Given this result, I worry that the (successful) AdaBoost-run for Paintings may just be coincidence and would possibly disappear if re-executed.

A more detailed discussion on why News articles performed so much worse is warranted. Given that the results were essentially random it would be imperative to understand why the method failed here. One amelioration would be to apply the technique to more example topics.

##### ----------- Detailed Review -----------
###### == Introduction ==

- Deep Learning promises, that Features in raw data no longer need humans to be identified. Instead, learners use multiple layers of abstraction to "understand" the principles behind the data. While Deep Learning can't be applied to every problem yet, it does very well for image (raw-) data and could be a baseline for your Painter-Example. Even more importantly, the Feature Learning part of deep architectures should be discussed in the related work, since you assume features to keep being engineered by human experts. 'Deep learning' by Yann LeCun et al in Nature (2015) provides a good introduction

- AdaBoost, the technique the paper is based upon, is very sensitive to noise/outliers because of its exponential loss function. A discussion of this weakness would be necessary, because crowd answers are inherently noisy. This may also influence the reproducibility of the papers evaluation.

###### == Method ==

- The algorithm on page 2 is very dense in its information content. I suggest to include a flow-chart on the same page with a high-level overview over the individual operations.

- Page 3 with its formalisms requires very careful reading to understand. Maybe a reader could be helped by using a practical example that could be applied as each variable is explained?

###### == Evaluation ==

- How were the images from the two painters acquired from these websites? Did you first download all images and then randomly select 200 each? Or did you crawl 200 pages directly from the (sorted) list on the website? In the latter case, the dataset might be biased as only the 200 most popular images of each actor may have been included.

- The News-article run of AdaFlock shows clears signs for overfitting: the performance on your training set is steadily increasing while the performance on the test set remains more or less similar to a random classifier.

- Given that the 2nd experiment produced a classifier similar in quality to random (=0.5 Accuracy on test set), it is very important to find out why AdaFlock works so well in the first / not so much in the second evaluation. The current explanation should be extended. One could start by including numbers to the subjective/objective thesis: how many objective features were there in each case? Why does the news-Experiment lead to more subjective features in the first place? The Majority Vote was configured equally in both cases, so stating that it was more likely to accept subjective Features in one experiment than the other is not helpful as its obvious given the result.

- In the paper, each topic (Painting / News) is executed only once. Given the nature of the algorithm and the crowds noisiness, I assume that the results for each topic may differ with each execution. There may be value in re-executing at least one of the two evaluations to see whether the observed results are just coincidence.

- There are still some typos and grammatical mistakes in the text that hamper readability.

###### == Related work ==

- reference numbers are missing in various places.


#### ----------------------- REVIEW 2 ---------------------
- PAPER: 656
- TITLE: AdaFlock: Adaptive Boosted Generation of Crowd Features for Predictive Modeling
- AUTHORS: Ryusuke Takahama, Yukino Baba, Nobuyuki Shimizu, Sumio Fujita and Hisashi Kashima
- Originality: 2
- Impact: 2
- Reproducibility: 2
- Overall evaluation: -4

##### ----------- Strong Points -----------
- Well-motivated problem to tackle
- Interesting data sets used for experiments, both visual (paintings) and text-based (news articles)

##### ----------- Weak Points -----------
- The paper feels like incremental improvement from related work
- More description and background about boosting and the relationship to the related work HumanBoost and FilterBoost would have been helpful in main part of paper

##### ----------- Detailed Review -----------
This paper presents AdaFlock, a technique for crowd-based generation of features for creating training data for classifiers. It improves upon the related work, Flock,
by adaptively choosing examples to re-ask the crowd for features; this is an iterative process. This "boosting" is accomplished by applying techniques from related work in HumanBoost and FilterBoost. The authors show that, as in HumanBoost, AdaFlock will terminate in T rounds to reach a given error (assuming the weak learner has error less than 0.5). Experimental results demonstrate that AdaFlock yielded more informative features, and less overlap, than Flock and had higher classification accuracy for the paintings data set.

The problem the paper tackles is an interesting one, however I am concerned about the level of contribution in this paper. The terse description of AdaFlock vs. Flock vs. Filter[Boost] in Section 3 made it difficult to identify the particular contributions of AdaFlock and what ideas and techniques were adopted from related work.  It appears that the original Flock work did both crowd-based feature definition and labeling, and that the selection of examples to revisit was done by HumanBoost using Filter. Throughout Section 3, there are mentions of steps and theoretical guarantees being "similar to HumanBoost", which I interpreted as "the same as HumanBoost, as the minor differences are not meaningful". Table 3 later in the paper helped clarify somewhat, but still leads me to believe that AdaFlock = Adaptive Triple + Flock.

I also would have been interested in how the crowd generated the feature definitions during that stage of the process. I.e., is the text of each feature in Table 2 the result of some editing or aggregation of worker responses?


#### ----------------------- REVIEW 3 ---------------------
- PAPER: 656
- TITLE: AdaFlock: Adaptive Boosted Generation of Crowd Features for Predictive Modeling
- AUTHORS: Ryusuke Takahama, Yukino Baba, Nobuyuki Shimizu, Sumio Fujita and Hisashi Kashima
- Originality: 4
- Impact: 3
- Reproducibility: 3
- Overall evaluation: 3

##### ----------- Strong Points -----------
- Crowdsources the representation of the data
- Good use of human intelligence
- Algorithms improve accuracy
- Combines the best of machine and humans: boosting from machines and representation learning from humans

##### ----------- Weak Points -----------
- Details missing for what the workers were asked
- The paper presentation could clarified

##### ----------- Detailed Review -----------
This is a nice paper on crowdsourcing in which, beyond simply labeling data, humans are asked to provide features that explain what is different between examples in positive and negative sets. It uses boosting to ask humans to find features of data for classification.

It is well known that finding the right features to describe data is one of the most important parts of machine learning. Using humans to help with this is a good use of their intelligence. Asking a human to look at an image and classify it as Cat or Dog is mindless, but asking them what is different (or common) to a set of images uses more of the human processing power. It has the potential to make learning algorithms not only cheaper to run, but much more accuracte.

This paper builds on four prior works: Adaboost, HumanBoost, Flock, and AdaptiveTriple. However, it is conceptually different from these prior works in important ways.

The algorithm intelligently selects which "hard" examples that the classifier is struggling with, to show a human and solicit a feature. While the math is very similar to prior work, the application is very cool.

Experimental results show empirical that the adaptively solicited features improve performance over non-adaptively solicited features.

It would be nice if the exact phrasing (or a translation) of the questions in worker tasks could be provided.

I like this paper very much and hope it is appears in WWW. If not, another appropriate venue would be HCOMP, the new conference on human computation and crowdsourcing.


#### ----------------------- REVIEW 4 ---------------------
- PAPER: 656
- TITLE: AdaFlock: Adaptive Boosted Generation of Crowd Features for Predictive Modeling
- AUTHORS: Ryusuke Takahama, Yukino Baba, Nobuyuki Shimizu, Sumio Fujita and Hisashi Kashima
- Originality: 3
- Impact: 2
- Reproducibility: 2
- Overall evaluation: -2

##### ----------- Strong Points -----------
The idea of iterative feature extraction using crowdsourcing is interesting.

##### ----------- Weak Points -----------
The evaluations of the algorithm, either theoretically or empirically, are not satisfying.

##### ----------- Detailed Review -----------
This paper studies the problem of extracting features for machine learning problems using crowdsourcing. The main contribution of the paper is to propose AdaFlock, an iterative process for feature generation, inspired by AdaBoost. The high-level intuition is to iteratively extract features from data points that are hard to classified with the current features.

Overall, I really like the concept of the paper. However, the theoretical analysis is quite limited and the experiment results are not too convincing. It is hard to really judge the performance of the algorithm. I would lean towards rejecting the paper in its current form.

More comments:

- I am not too convinced by the current experiment results. The performance of AdaFlock might depend on the features generated by earlier workers. Given there are essentially two data points in the experiments, I have concerns whether we can get the same qualitative results when duplicating the experiments.

- I appreciate that the authors report the results of both their experiments, even when one of them is not as promising, and attempt to provide explanations. I think it’s nice to understand when and why the algorithm performs well.

- I would be interested to see how well the method by Zou et al. [17] performs in the same setting. Although they focus on unsupervised learning, their method extracts more diverse features and might generate good supervised learning guarantees. It might also be a good idea to incorporate some of their ideas in AdaFlock, given that there are still 21% repeated features in the painting task.

- Minor: In the experiments, m is set to 20.  Doesn’t that mean that each worker is presented 10 positive and 10 negative examples, instead of 3 positive and 3 negative examples as in the current description?


#### -------------------------  METAREVIEW  ------------------------

There is no metareview for this paper

## [WWW 2017] Explanation of the numerical review scores
Dear Ryusuke,

We noticed that our notification email did not include an explanation of the review scores. Please find the textual explanation of the scores below. These same explanations were provided to the reviewers.

Thank you again for submitting your work to WWW 2017. We hope to see you in Perth in April.

Best regards,

Eugene Agichtein and Evgeniy Gabrilovich
WWW 2017 PC Chairs


-------

##### Originality (*). How innovative is this paper?
-  5: excellent (truly innovative)
-  4: good (sufficient novel ideas)
-  3: fair (some novel ideas)
-  2: poor (mostly known stuff)
-  1: very poor (has been said many times)


##### Impact (*). How impactful is this paper going to be?
-  4: excellent (will open a new research direction or impact how people conduct research)
-  3: good (will influence many researchers; likely to be highly cited)
-  2: fair (typical paper, will have some follow-up work and citations)
-  1: poor (few people will be interested, little follow-up work expected)


##### Reproducibility (*). Is it likely that the authors' results or insights can be reproduced on the same or similar datasets? Note: we do NOT require the authors to make their data publicly available (albeit doing so is certainly great). We DO, however, expect the authors to describe their methods and the datasets they used in sufficient detail, so that people skilled in the art can collect substantially similar data and reproduce the findings.
-  4: excellent (methods and data descriptions are crystal clear; code and/or data made available)
-  3: good (methods and data are described in sufficient detail to re-implement by others) [most acceptable papers should do this]
-  2: difficult (methods and data are described in reasonable detail, yet some key details are missing)
-  1: impossible (methods or data are not sufficiently described)


##### Overall evaluation (*). Your overall recommendation for this submission:
-  6: strong accept
-  3: accept
-  -2: weak reject
-  -4: reject
-  -6: strong reject

-------