# Welcome to the Analysis-of-the-Titanic-Data wiki!
## Analysis
To perform a full analysis of the survivor or death of the travelers traveling in the Titanic given in the dataset.
It contains the Hive query Language Files to load the data into the Hive warehouse and perform cleaning operation to remove the null values. In addition to this, it shows the analyzed Data of Titanic Dataset in the train.csv file using Tableau.
### Dataset
Data was collected from the Kaggle from the problem Titanic crash problem file name train.

### Hive queries
This set of the query language is used to import the data into the Hive Warehouse from the location where the data is stored. (Note:- The data that doesn't follow the specified structure will replace it with NULL value so make sure to remove those null values from the result.) And also to create a view and final desired data set values enough to generate a detailed analysis and remove the unwanted and clear null values from the dataset. (The null values in the Age column was replaced with the average value of the data set.)

### Conclusion
On seeing this analysis we can say that most of the person who embarked for the journey titanic were Male. The highest number of person died during the crash were male and between 20-70 age group. The Average fare of the Titanic that highest was charged was from the Cherbourgh town. The almost equal number of Female and Male embarked from the Queenstown. If the person who embarked from the Southhampton had most likely not survived the Titanic crash. If the person's Gender is Female it is most likely they have survived the Titanic crash.
