* We selected the most popular food & drink apps from the US AppStore, including Doordash, Ubereats, Grubhub, and Postmates, since they are established apps with numerous users and thus a high volume of reviews.

* While attempting to fetch reviews for the designated applications, we were unable to establish a connection because the target machine actively refused it. This occurred likely due to a high volume of requests, which were possibly interpreted as a malicious bot attack. To solve this problem, we changed the connection properties in the AppStore package by adding headers to the request, giving the illusion that each request was performed by an individual on a browser. 

    
<img width="467" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/457517f0-4f77-4e93-af96-0c8d703aa477">


* We corrected a wrongly given value property during the .csv file preprocessing. 

    
<img width="468" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/8ff32204-64f4-4ce9-933c-2bbde802df65">


* We encountered an issue with the incorrect execution order in the code. To get accurate results, we executed the codes in the preprocessing procedure before splitting the reviews into sentences. This modification made the results in the processed .csv file more accurate and reliable.

* Data processing during the preprocessing section was incorrect. We corrected the data columns in the .csv file.

    
<img width="467" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/a987f168-821c-4225-a650-562700960857">


* We faced a major issue at the seventh section of the code, which processes data according to the extracted features. This section was not provided in the code, preventing further implementations. This necessitated the writing of elaborate code afterwards.

* In the sentiment strength detection section, the provided code failed to correctly interpret the phrases even though features were assigned to evaluate the score. We used another sentiment module named TextBlob, instead of SentiStrength, to obtain a more optimized and better-performing code. The predominant parts of the code had to be rewritten.

    
<img width="467" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/1c4c4f28-baae-49b7-999b-950e1a808465">


* Switching to another module changed the output, which we then converted to an eligible version for processing in the remaining procedures. This improved runtime and resulted in more simplified inference. As a drawback, detail and precision in the result suffered.

* The original code allocated resources to distinguish Arabic words as well. Since the applications in question are primarily used in the United States region, we removed this section to improve the general runtime of the code.

* The processed reviews needed attached ratings to proceed with the research. This section was missing in the original code, necessitating the writing of a new code block for this purpose. After this refactoring, the reviews were suitable for processing in the ensuing sections.

    
<img width="467" alt="image" src="https://github.com/JohnsL-U/App-Feature-Extraction/assets/93824716/00461766-638d-4847-a321-add5fd64d6ba">
