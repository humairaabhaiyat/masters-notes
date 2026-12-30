## Application of recommender systems in education
- rs in education has offered personalised and intelligent guidance [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=4&selection=51,4,55,8|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- university enrolment -> proposed programs based on student interests  [[Recommender System for University Degree Selection.pdf#page=4&selection=32,25,33,61|in]] [[Recommender system for university degree selection]]
- Career guidance rs and degree rs [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=4&selection=64,1,94,46|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]

## Factors used in recommendations
- if student enrol in similar courses and student A receive a good grade likely student B will also receive a good grade, However does not consider  academic behaviours [[Recommender System for University Degree Selection.pdf#page=4&selection=62,37,65,16|in]] [[Recommender system for university degree selection]]
- Hobbies
- Personal interests
- career aspirrations
- Academic data
- Personality type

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



### [[CoDeRS a computing degree program recommender system using machine learning algorithms]]

- Recommends computing degree programs eg data science animation, game development 
- uses 6 stage process
- integrate user profile (hobbits, interests, career aspirations), academic data and personality types
- Multinomimial naive bayes applied to user profile
- content based on academic data
- big five inventory to personality types
- personality matching used consime similarity
- Evaluated by getting 20 highschool student to use the system [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=1&selection=57,2,108,54| in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- data drive solution that addressed uninformed decision and lac of inofrmation (addresses mismatch) [[CoDeiRS a computing degree program recommender system using machine learning algorithms.pdf#page=2&selection=81,14,85,45|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- solution also offers educational planning and promoted informed decision making which also support digital transformation in higher education [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=2&selection=134,43,144,47|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]

#### Structure
- Introduction
- Theoretical basis
	- Degree Program choice (just discusses the kubj between degrees and factors leading to the choice)
	- students interests, hobbies, career aspirations and personality types
	- Recommender systems and their usuability 
	- AI driven transformation for education
- Software description
	- software development

#### Objectives
- Design and develop a software application that recommends computing degree program based on various student data points (academic data, interests)
- Evaluate the quality using systems quality dimensions in terms of user experience, usuability, reliability, users satisfaction and performance metrics (accuray, precision and recall) [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=2&selection=184,1,208,22|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]

#### model
- Web recommender system
- developed through 6 state prototype process model - functional and easy to use
- Data collected by getting students to participate in a survey.
- Multinominal naive bayes algorithm used for text classification student profiles [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=5&selection=216,4,218,8|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- Content based use to analyse  textual and academic data (grades & national assessment exam scores).
- Grades consisted of Math, Science, English results were in ranges eg 75-79 [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=5&selection=223,15,237,63|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- Numerical academic performance indicators were transformed using rule based discretization. The continous grade values where converted into categorical representations and used as part of the feature set in content based filtering
- Cosine similarity used in finding similarity of personality types, (big 5 personality inventory model) [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=5&selection=272,0,274,15|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- The software would recommend that users take a computing degree program if it is recommended by at least two of the algorithms.
- Algorithms used is efficient and perform well on small to medium data sets [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=6&selection=162,46,166,56|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- 
##### Data collection
- uni student completed survey -> gathered aspirations, hobbites and interests
- removed stop work and used stemming

#### Limitations
- Hybrid + Deep learning not implemented due to limitations in dataset


#### Testing and evaluation
- 20 highschhol students tested
- ranking metrics (precisionk, recallK and NDCGK) was not used
- Accuracy, prediction, recall was used because the recommendation was treated as a classification task (determining which degree program is approximately most suitable for a student)
- Dataset split 70% training and 30% testing [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=9&selection=18,0,20,8|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]

#### limitations
- Effectiveness not established on larger student populated
- Not scaled for broader deployment  [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=13&selection=29,35,43,30|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
- Include socio economics factors
- Include more advance model hybrid and deep learning [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=13&selection=144,25,157,25|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
-