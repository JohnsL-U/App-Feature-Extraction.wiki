
<img width="485" alt="Screenshot 2023-06-08 at 2 21 59 AM" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/386aafd1-527b-487b-8c3a-6c78271e2979">


A. Data Collection and Preprocessing
Each review is considered at sentence level since each sentence could have a different sentiment towards the aspect. 
- 1st step is to split comments into sentences.
- 2nd step is Data Cleaning:
  - Replacing shortcuts (u -> you, & -> and) and contractions (can't -> cannot)
  - Lowercase the sentences
  - Removing newlines, punctuation, non-English words, emojis, numbers, app names, cities, and countries
  - Dropping the empty sentences
- 3rd step is Part of Speech (PoS) Tagging:
  - Only keep nouns, verbs and adjectives 
- 4th step is Lemmatization:
  - Reducing the variant forms of a word to the base form (caring -> care, told -> tell)
- 5th step is Tokenization:
  - Separating sentences into words for further analysis

B. Apps Aspect Extraction
Extracting the aspects in 4 steps:
- Collocation Extraction:
  - Expressions with two words
  - Bigram collocations (captures context)
- Unifying Synonyms:
  - Eliminating different terms that have the same meaning
  - Otherwise, could appear in different clusters (issues with Kano Model)
- Filtering Sentences:
  - Extracted aspects are used to filter sentences that don't have at least one aspect word. Resulted sentences are called "Reference Sentences"
- Weighing Aspects:
  - Measures aspect importance to the user
  - Term Frequency – Inverse Document Frequency (TD-IDF)

C. Evaluation of Apps Aspects Satisfaction
- Sentiment Analysis:
  - The aspects are mapped to the reference sentences they are in
  - SeniStrength is used to get a positive (1 to 5) or a negative (-1 to -5) value for sentiment scores. These are then converted into one range as proposed by Guzman and Maalej.
- Calculating Aspect Satisfaction / Dissatisfaction Values:
  - Two equations proposed by Chen et al. are used to determine values for satisfaction / dissatisfaction.
  - These equations use reference sentences, sentiment scores, and weight of the aspect as inputs

D. Extracting Attractive App Aspects
- Selecting clustering Algorithms:
  - K-means and Agglomerative hierarchy clustering algorithms were used
  - This helps to find a pattern in data
- Estimating Optimal Number of Clusters:
  - Elbow method (within cluster sum of squares are not affected with the addition of a new cluster)
  - Silhouette method (measures the consistency and separation of clusters)

Validation Measures:
Either one of K-means or Agglomerative Hierarchy algorithms is selected based on their performance in the internal validation. Then the better performing algorithm is used for external validation. Upon completion of this process, generated clusters are analyzed for Kano categories. 

- Internal Validation:
  - Dunn index (compactness of data inside a cluster)
  - Silhouette index
  - Calinski-Harabasz index (variance ratio criterion)
  - Uses k-means clustering to get clustering results for different values of k

- External Validation:
  - Performance of clustering algorithms compared to direct observation through a user survey.
  - User survey asks participants to read the aspects and their definition and then categorize them into one of the Kano categories for the 5 food & drink delivery app. The aspect with the highest Kano category vote is selected.
  - The survey was used to improve the internal validation algorithm (either one of K-means and Agglomerative hierarchy) and for external validation results (Statistic methods such as: Rand index, Recall, Precision, and F1-Score are employed)
  - The higher values of these measures, the better the results of our clustering approach
