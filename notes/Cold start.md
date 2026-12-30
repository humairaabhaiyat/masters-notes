- causes accuracy and quality issues [[Cold start problem in recommender system methodologies performance evaluation and performance.pdf#page=1&selection=544,0,551,1|in]] [[Cold start problem in recommender system methodologies performance evaluation and performance]]
- Approaches are categorised in two main groups: data oriented approaches and technique oriented approaches. [[Cold start problem in recommender system methodologies performance evaluation and performance.pdf#page=3&selection=73,0,83,10|in]] [[Cold start problem in recommender system methodologies performance evaluation and performance]]

## Types of cold start
- User cold start
- Item cold start
- System cold start : deploying a system without data [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=2&selection=113,27,119,37|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]
- 

## Data drive approaches
- uses different information and their connections considering both users and objects feature to mitigate user and item cold start [[Cold start problem in recommender system methodologies performance evaluation and performance.pdf#page=3&selection=85,0,91,6|in]] [[Cold start problem in recommender system methodologies performance evaluation and performance]]
- eg using data social networks, data indicating trustworthiness and data from various fields
- Social network data used to improve rating profiles of user who lack sufficient ratings and trust information.

## Technique/ Approach driven strategies 
- creates new algorithms, employs a blend of techniques and utilizing various recommender system approaches,
- Introduces novel algorithms eg clustering knn, generic algorithms [[Cold start problem in recommender system methodologies performance evaluation and performance.pdf#page=3&selection=125,0,153,5|in]] [[Cold start problem in recommender system methodologies performance evaluation and performance]]


## Solutions

### Generative adversarial network approaches
- Generates data samples using two neural networks: a generator and discriminator.
- Generator produces synthetic data while the discriminator identifies whether the data is real or fake.
- In training the generator aim to produce realistic samples
- Discriminator seems to enhance ability to detect real data from the generated samples [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=2&selection=208,1,223,37|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]
- Some models requires retraining if user preferences change, therefore expensive 
- But there are GAN solution that reduces training time [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=3&selection=55,0,58,54|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]


### Associative rule mining 
- Identifies patterns and relationships in a dataset by using distinct transactions.
- Solutions can use FP growth algorithm, apriori
- Some proposed solutions do not capture user preferences over time [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=3&selection=116,0,135,40|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]

### Data imputation approaches
- identifies and replacing missing values in a dataset [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=3&selection=199,6,201,32|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]
- users can fill in missing data, or use deep learning model to  impute the missing ratings
- Inaccurate values could affect entire system [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=3&selection=233,0,234,32|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]


### Active learning 
- querying active user to obtain required information eg ratings or preferences.
- Strategies involves presenting items to user to get information and user rates the item and cosine similarity used to identify similar items [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=4&selection=38,18,41,33|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]
- refer to  [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=4&selection=16,0,17,25|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]] to look into possible solutions for active learning
