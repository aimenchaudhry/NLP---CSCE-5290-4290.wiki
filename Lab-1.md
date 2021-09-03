#Aimen Chaudhry CSCE 4290 Team member: Kalyan Bandaru 


Questions:
1.	Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.
Stopwords are used to disregard insignificant words, like The, Of, a, an, and so on, from text processing as they are usually not informative and can cause burden on the memory. They can also cause distraction. It is not necessary to remove stop words for NLP frequency distribution because sometimes these words might contribute to meaning. While their presence can affect frequency distribution, without removing stopwords NLP would still work.

2.	Based on high frequency words what information you can extract from the graph?
It helps realize the context of text and identify major topics discussed.
The most used word is original which may indicate that it was an original idea or that the article contains history of the idea of SpaceX – the second most frequent used word. This article is definitely about SpaceX as it is the second most frequent word as is a name of a project not just a general word. The word launch and space gives further hints about the type of mission this article is about i.e. space related. There are some important dates and months which may indicate the origin and launch date of the mission. 

3.	Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?

It is possible to make different visualizations for frequency distributions using different sources like matplotlib and same data for example.

`import matplotlib.pyplot as plt #to use matplotlib`
`import numpy as np`
`%matplotlib inline`
`plt.hist(clean_tokens, 10, #histogram declaration`
         `density=True,`
         `histtype='bar',`
         `facecolor='b',`
         `alpha=1)`

`plt.show()`
 