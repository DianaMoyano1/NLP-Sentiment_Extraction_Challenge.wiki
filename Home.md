# Emotion Extraction using simple transformers
## For ages 18+
![SimpleTransformers](https://i.ibb.co/gMyXvKJ/Simple-Transformers.png)

This project was completed as part of the "Twitter Sentiment Extraction" Kaggle competition in June 2020 (https://www.kaggle.com/c/tweet-sentiment-extraction).  This project involved extracting the text related to emotions found in Tweets.  Our team submitted this git hub project to Kaggle, we scored in top 1000 :)

**We hope that this project will help you get a jump start on sentiment extraction!**

_Our code is largely based on the simple transformer work done by Jonathan Besomi: https://www.kaggle.com/jonathanbesomi/question-answering-starter-pack_


## Umm...so what is "Sentiment Extraction" again?

Sentiment **extraction** takes sentiment **analysis** to the next level.  In legacy NLP tasks it was enough to predict the emotion of a certain tweet, for example:

| Tweet        | Predicted Sentiment    | 
| ------------- |:-------------:|
| Shia LaBeouf is my hero!      | Positive | 


However, sentiment **extraction** is a more advanced form of NLP that extracts the words that contribute to that particular sentiment.  For example, see the example below:

<center>

| Tweet        | Predicted Sentiment    | **Extracted** Text  |
| ------------- |:-------------:|------------- |
| Shia LaBeouf is my hero!     | Positive | hero! | 

</center>

## Business applications

Sentiment extraction has important business applications such as identifying additional information from tweets, product reviews, customer service.  If you have the words the cause positive, negative, or neutral sentiment than you can use that data to improve your business.  

* This is a smarter way to understand what is causing customer’s reactions. We are not extracting n-grams or simple words; we are extracting a contextual text that is associated to a sentiment

* Business will be able to better prioritize numerous messages based on the sentiment and its cause

* As opposed to traditional NLP methods, SimpleTransformers can be easily applied without too much pre-processing. Business can focus more on the business value instead of the process to get there (analytical skills still required though).

## How does playing with Transformers help with NLP?

NLP is an exciting area of artificial intelligence and machine learning.  There are numerous algorithms and models for completing traditional NLP tasks such as: 
- Information extraction
- Topic modeling
- Summarizing
- Similarity
- Etc..

However, for the purpose of sentiment extraction, **transformers** are the only way (that we know of) to extract the text related to the sentiment in these Tweets.  

Transformers for machine learning is a relatively new and advanced AI technique for NLP tasks.  Transformers are a deep learning technique, i.e. an advanced neural network architecture that is suited for identifying meaningful relationships in unstructured data (such as text).

Section 2 will go into more detail on this.



