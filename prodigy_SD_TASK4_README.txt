 Task-04: Sentiment Analysis on Twitter Data
 Overview

This project analyzes and visualizes sentiment patterns in social media data (Twitter).
It helps in understanding public opinion and attitudes towards specific topics or brands.

The dataset used is twitter_training.csv from Prodigy InfoTech’s sample datasets.
Each row contains:

id – unique identifier

entity – brand/topic name

sentiment – original sentiment label (Positive/Negative/Neutral/Irrelevant)

text – tweet content

We apply NLP techniques to clean the data and VADER sentiment analysis to predict sentiment.

 Requirements

Make sure you have Python installed (>=3.7).
Install dependencies with:

pip install pandas numpy matplotlib seaborn wordcloud nltk

 Files

twitter_training.csv → Input dataset with tweets.

twitter_sentiment.py → Python script for sentiment analysis.

twitter_sentiment_results.csv → Output file with predictions.

 Usage

Run the script:

python twitter_sentiment.py

 Steps in the Script
1. Load Dataset
df = pd.read_csv("twitter_training.csv")

2. Clean Tweets

Remove URLs, mentions, hashtags, special characters.

Convert text to lowercase.

def clean_text(text):
    text = re.sub(r"http\S+|www\S+", "", text)
    text = re.sub(r"@\w+", "", text)
    text = re.sub(r"#", "", text)
    text = re.sub(r"[^a-z\s]", "", text.lower())
    return text

3. Sentiment Analysis

Use VADER (NLTK) to assign sentiment scores.

Classify into Positive, Negative, Neutral.

from nltk.sentiment.vader import SentimentIntensityAnalyzer
sia = SentimentIntensityAnalyzer()
df["score"] = df["clean_text"].apply(lambda x: sia.polarity_scores(x)["compound"])

4. Visualization

Bar Chart → Distribution of sentiments.

WordClouds → Most frequent words in positive & negative tweets.

5. Save Results
df.to_csv("twitter_sentiment_results.csv", index=False)

 Example Output
Sentiment Distribution
Positive    12500
Negative     8400
Neutral      3200

Sample Predictions
Tweet (cleaned)	Predicted Sentiment
"love this new phone model"	Positive
"worst service ever"	Negative
"update available for download"	Neutral
 Conclusion

This project provides:

Insights into how people feel about brands/topics on Twitter.

Easy visualization of sentiment distribution.

Word clouds highlighting frequent words in positive vs negative tweets.