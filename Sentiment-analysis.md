Title: Twitter Sentiment Analysis in R

Description: This script performs sentiment analysis on a dataset containing tweets related to ICOs (Initial Coin Offerings). It cleans the text data and calculates sentiment scores using various sentiment dictionaries (syuzhet, afinn, bing, nrc, and sentimentr).

Dependencies:

tm: Text Mining Library
syuzhet: Sentiment Analysis Library
sentimentr: Sentiment Analysis Library
textclean: Text Cleaning Library
Step-by-step explanation:

Set the working directory and read the dataset.
Load the required libraries (tm, syuzhet, sentimentr, and textclean).
Create a corpus (collection of texts) from the tweets using the "tm" library.
Inspect the first 10 tweets.
Clean the text data by:
a. Converting the text to lowercase.
b. Removing stopwords, numbers, punctuation, and URLs.
c. Removing non-ASCII characters and non-essential words.
d. Stripping whitespace.
Inspect the cleaned tweets.
Perform sentiment analysis using the "syuzhet" library.
a. Calculate the mean scores for 8 emotions (anger, anticipation, disgust, fear, joy, sadness, surprise, and trust) and overall positivity and negativity.
b. Calculate sentiment scores for the first 10 tweets.
c. Calculate mean sentiment scores using the afinn, bing, nrc, and syuzhet dictionaries.
Perform sentiment analysis using the "sentimentr" library.
a. Get sentiment scores for each tweet.
b. Calculate the mean sentiment score.
Display the mean sentiment scores for all dictionaries and emotions.
Save the sentiment scores in a dataframe and copy it to the clipboard to paste in Excel.
To use this script, simply replace the dataset file name ("ABCXYZ.csv") with the desired dataset file name containing tweets in the "ICOtweets" variable. The script will then perform sentiment analysis on the dataset, and the results can be pasted into an Excel file for further analysis.
