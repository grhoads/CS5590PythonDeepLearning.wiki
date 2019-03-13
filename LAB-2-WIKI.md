# Program #1.)
* The problem states: Pick any data set from the data set sheet in the class sheet or online which includes both numeric and non-numeric features.
- For this problem we decided to go with the cars data set that was used for in class programming due to familiarity.
## Part A.)
* "Perform exploratory data analysis on the data set"

We begin this problem by importing necessary python libraries:
* pandas
* numpy
* sklearn

1. To get this kicked off we read the csv file with pandas and then split the sets randomly with numpy.
2. We then create training and test data sets
3. Next we handle the categorical data by applying the test and train with the correct data
4. After test and train are officially initialized we then created and assigned the X and Y trains as well as the X test:
> `X_train = train.drop(" brand", axis=1)`

> `Y_train = train[" brand"]`

> `X_test = test.drop(" brand",axis=1)`

## Part B.)
* "Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result."

This is the meat and potatoes of the program. 
1. Here we start with the SVM algorithm and utilize the SKLearn library's .svm functions. using the .fit() function we use X_train and Y_train as parameters and finally initializing the prediction using .predict()
2. We then go on the KNN algorithm using the KNeighborsClassifier of SKlearn. once again using .fit() and .predict(). The main difference of this algorithm is the use of `KNeighborsClassifier(n_neighbors=3)`
3. Finally we come to the implementation of the Gaussian algorithm using GaussianProcessClassifier(). We once again use the X and Y trains and then create a Y prediction.

### Final Results:
Our ending results/output for this program using the cars.csv file were as follows: 
* SVM accuracy is: 100.0
* KNN accuracy is: 83.33
* GAUSSIAN accuracy is: 100.0

# Program #2.)
* The problem states: "Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn."

Let's look at the libraries used in this problem:
* pandas
* sklearn
* matplotlib

## Part A.)
* "Report which K is the best using the elbow method."

1. To get things going first we need to load the data set. We went with the pre-loaded iris data set provided by sklearn.datasets.
2. After initializing necessary variables and assigning, we perform standardization using scaler.
3. Then we created a for loop to determine KMeans Clustering. 
4. The data is then shared through matplotlib in a beautiful elbow graph showing the SSE to be approaching 600 at 0 clusters and approaching 0 at 9 clusters.

## Part B.)
* Evaluate with silhouette score or other scores relevant for unsupervised approaches 
* Unfortunately we were unable to perform EDA so there is no comparison to be shown. However, we were able to show the Silhouette Coefficients.

1. using sklearn and an X and Y variable which contain iris data and target, we created a for loop which uses the silhouette_score() function and kmeans.labels to gather the coefficients.

### Final Results:
* We ended with a elbow graph with SSE approaching 600 at 0 clusters and approaching 0 at 9 clusters.
* Output for silhouette coefficient: 
at n_clusters = 2: 0.68104.
at n_clusters = 5: 0.48874.
at n_clusters = 10: 0.327608.

# Program #3.)
"Write a program in which takes an Input file, use the simple approach below to summarize a text file":
1. Read the data from a file. 
2. Tokenize the text into words and apply lemmatization technique on each word.
3. Find all the trigrams for the words.
4. Extract the top 10 of the most repeated trigrams based on their count.
5. Go through the text in the file
6. Find all the sentences with the most repeated tri-grams
7. Extract those sentences and concatenate
8. Print the concatenated result

* In this problem we use the nltk and operator libraries available in python




