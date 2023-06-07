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