## Application of recommender systems in education
- university enrolment -> proposed programs based on student interests  [[Recommender System for University Degree Selection.pdf#page=4&selection=32,25,33,61|in]] [[Recommender system for university degree selection]]


## Factors used in recommendations
- if student enrol in similar courses and student A receive a good grade likely student B will also receive a good grade, However does not consider  academic behaviours [[Recommender System for University Degree Selection.pdf#page=4&selection=62,37,65,16|in]] [[Recommender system for university degree selection]]
- 

## Related studies
### [[Recommender system for university degree selection]]
- Recommenders degrees for new students
- Uses machine learning
- predicts academic performance on standardised tests at the end of college which leads to recommendations to career paths - better performance [[Recommender System for University Degree Selection.pdf#page=2&selection=81,66,82,74|in]] 
- Integrated academic and socioeconomics data
- Works well for countries in lower human development index where students cannot easily access information   [[Recommender System for University Degree Selection.pdf#page=6&selection=10,0,11,83|Recommender System for University Degree Selection, page 6]]
- It student has financial constraints or limited access to educational resources the rs would recommend based on student academic abilities and consider factors like financial limitations and personal fit between student and university 
- Trained on 4 supervised learning algorithms because did not know which one was the most efficient (no free lunch theorem)
- XGboost performed best used RSME 
- Incporate XAI to increase trust
- Limitations : alogorithms has high resources needed, performance dependent on quality of inputs data betwee 2006-2019

#### Structure 
- Introduction
- Related work 
- Theoretical framework
- Materials and methods
	- Proposed modelling structure
	- data
	- Data preprocessing 
	- Descriptive data analysis
	- Performance metrics
	- Root mean square value
- Results
	- Model testing
#### Data in [[Recommender system for university degree selection]]
- Data set includes final stage of secondary school and university data
- Includes standardised tests student complete end of high school 

#### Model used in [[Recommender system for university degree selection]]
- Supervised learning model used to train the model to predict university exam results based on the data from high school
- key variables identified in the university standardised exam
- created 4 models to find the best, knn, GLMNET, XGboost and random forest
- split data 80% training and 20% testing using 10 fold cross validation
- input variable are student information clarified in 3 categories -> standard test results, socio economnic info in high school and standardised results in college


> [!NOTE] Formula [[Recommender System for University Degree Selection.pdf#page=6&selection=58,0,78,1|Recommender System for University Degree Selection, page 6]]
> y = f (X1, X2, . . ., Xn) + ε,
> y -> the predicted uni test average result
> x1 , x1 ...  -> inputs 
>  ε error arising from discrepancy between actual and predict value 
>  f the algorithm used in the supervised machine learning model 

#### Questions answered in paper
1. How to generate recommendations of careers to study at university for new students based on academic and socio-demographic data?
2. What features have the most significant impact on the recommendation of which career to study?
3. Which machine learning model offers the best prediction performance? 

#### model
- created 5 machine learning models
- divided dataset -> 80% training and 20% testing and used 10 fold cross validation where data set is split into 10 equal halves
- 9 used for training set and 1 used for test set
- Mean value of predictive outcomes from the team rounds is used to evaluate the model [[[Recommender System for University Degree Selection.pdf#page=8&selection=61,0,71,20|in]] [[Recommender system for university degree selection]]
- input variables: student information (standardised test results, socioneconomic information in highschool, standardised test results in college)
- New student enters academic results and social variables and receives recommendations for the careers based on better performance probjects in the saber pr uni exam results

#### Data analysis 
- Displays a table of the results [[Recommender System for University Degree Selection.pdf#page=10&selection=16,5,16,23|in]] [[Recommender system for university degree selection]]
- Display gender distribution , mean, median

#### XAI
- RS should foster trust in the system and one of the ways is to explain to students on how their unique profile influenced recommendations
- The explainable artificial intelligence  helps with thig eg explaining based on you profile you recommended to study engineering [[Recommender System for University Degree Selection.pdf#page=12&selection=15,21,21,30|in]] [[Recommender system for university degree selection]]


#### limitations
- Socio economics factors and academic based on a specific population and education context therefore wont have same impact across educational systems
- Future research should include datasets from multiple systems and wider demographic variables
- Transfer learning techniques can also be applied
- Quality and accuracy depends on input data, therefore inconsistencies /inaccuracies can affect performance therefore high qualify data and preprocessing is crucial
- The algorithms used require significate computation resources therefore is it a challenge for limited technical resources 
- Data was betweeen 2006 -2019 [[Recommender System for University Degree Selection.pdf#page=13&selection=65,1,67,28|in]] [[Recommender system for university degree selection]]
-


