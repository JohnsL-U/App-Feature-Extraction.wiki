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