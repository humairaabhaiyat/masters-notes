
## Objectives 
1. Building a recommender system. 
2. When data not readily available (due to popia cannot gain personal data from university )
3. Use machine learning
4. Recommend the main study program 


## Questions
- Difference degree vs study program
- What algorithms do I use
- What factors should i include in my model?
- What metric to analyse it 


## Factors use in past rs research 

| Factor           | Category                  | Include in my rs               | Reason for exclusion                                                                                                           |
| ---------------- | ------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Academic results | Academic background       | <font color="#ff0000">X</font> | Recommending south african courses. Cannot get this data due to Popia concerns from university                                 |
| Cost of programs | SocioEconomic - financial | -                              | Might include if can get the cost based on university BUT this means now you have to recommend the course with the university  |

## Ideas to describe model
1. Describe web recommender. 
2. describe the process similar to [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=5&selection=14,4,31,1|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
3. Explain reasons why you chose a specific algorithm example [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=6&selection=102,37,106,49|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
4. Show an illustrative example with student personas example [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=9&selection=87,22,90,38|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]
5. Can also show the built in algorithms used [[CoDeRS a computing degree program recommender system using machine learning algorithms.pdf#page=10&selection=30,2,32,47|in]] [[CoDeRS a computing degree program recommender system using machine learning algorithms]]


## algorithms to use 
- Check associative rule mining [[Addressing_the_Cold_Start_Problem_of_Recommendation_Systems_A_Comprehensive_Review_of_Traditional_and_Emerging_Solutions 1.pdf#page=3&selection=105,0,106,33|in]] [[Addressing the Cold Start Problem of Recommendation Systems A Comprehensive Review of Traditional and Emerging Solutions]]
- With associative rule mining you could do something like identify patterns by find relationships between degree and descriptions eg
- {{plants,animals}}->biology
- {{animals}} ->?? can recommend biology 