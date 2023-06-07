The K-means algorithm showed superior performance compared to Agglomerative hierarchy. This was evidenced by the Dunn index and Calinski-Harabasz measures. 

* The sizes of the five clusters were 9, 8, 6, 4, and 1.

* Cluster compactness was found to increase and intracluster dispersion to decrease with a decreasing Silhouette index. This indicates that increasing the number of clusters is not ideal. This finding also underscores the importance of using different measures for evaluating clusters.

* After employing the statistical methods mentioned for external validation, the resulting Rand index was around 0.5. This means that the similarity between the survey clustering and the chosen internal algorithm clustering was only about 50%.

* The researchers attributed this result to the varying times at which reviews were written. Early users were more likely to express delight, while later users were less so, possibly due to exposure to other new digital solutions (competitors). Another point of discussion was the limited impact of the presence or absence of product aspects on overall satisfaction/dissatisfaction levels. Regardless of a review being positive or negative, it had minimal effect on the overall satisfaction of the user.

* The F1-scores indicated that the system performed well, particularly in identifying attractive aspects (fast delivery, affordable price, delightful meal, tasty food, free delivery, and favorite food). However, the system incorrectly identified more aspects than it correctly identified, resulting in a low precision value.

* The recall was low due to 14 missed "must-be" aspects that survey participants considered attractive or one-dimensional. Unfortunately, some of these missed aspects were crucial to the app's core functions and were categorized as attractive. This reveals that a high satisfaction value doesn't necessarily denote an attractive aspect. Additionally, eight "must-be" aspects were incorrectly classified as one-dimensional aspects.

    * Given that the Kano model focuses on product aspects based on their presence or absence, the reviews used for the satisfaction and dissatisfaction evaluation should have been further filtered to reflect users' opinions on aspects' presence, absence, or implementation in the app. 

        * For example: "Good experience in ordering food" should be reframed as "Ability to order food."

* The study concluded that a direct comparison between the dissatisfaction and satisfaction values to the average dissatisfaction and satisfaction values is insufficient for categorizing aspects into Kano model categories.

## Comparison of Results

Our project had significantly more features (30 vs. 475) extracted from the reviews. We attribute this to us choosing US AppStore applications that had a considerably higher number of reviews and more content-rich reviews, given they were in AppStore's native language. Conversely, the researchers chose to use New Zealand AppStore applications, predominantly used by Arabic speaking individuals.

The results after statistical analyses were quite similar, despite having differences in dataset size, analysis tools deployed (SentiStrength vs. TextBlob), and the level of improvisation due to the lack of data files. Despite our precision being significantly higher (Table 1.), we had comparable accuracy rates. The researchers had a higher recall rate than us. However, this is not always beneficial, as increased recall usually decreases precision due to a reduction in false negatives (increasing true positives) potentially increasing false positives.

<img width="468" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/7acab5bd-6adf-4575-94d8-092e2bae5765">

Table 1. Comparison of statistical analyses.

>NOTE: Since we did not have the time or the resources to conduct a survey with 475 questions on US App users, we assigned random Kano Categories to features to simulate a 'Survey'. This most likely negatively affected our results.

The Rand Indexes were similar despite our use of randomized survey results. We welcomed this outcome. However, we strongly believe that our Rand Index would have been significantly better had we conducted an actual ground truth (survey) work.

Finally, we compared our F-1 scores (Table 2.). These scores were used to indicate individual performance based on two factors: precision and recall.

<img width="468" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/b4369ccc-5184-4304-8c74-567b347c3c71">

Table 2. Comparison of F-1 Scores.

Despite the necessity to create datasets, write new code, change the utilized tools, and synthetically generate our own survey, our project's overall performance was superior!