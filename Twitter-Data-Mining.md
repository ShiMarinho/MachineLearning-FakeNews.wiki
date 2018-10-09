##### Content
[Why Twitter data?](https://github.com/ShiMarinho/MachineLearning-FakeNews/wiki/Twitter-Data-Mining#why-twitter-data)<br/>
[Twitter Developer Account](https://github.com/ShiMarinho/MachineLearning-FakeNews/wiki/Twitter-Data-Mining#twitter-developer-account)<br/>
[Twitter Agreement, Policy and Rate Limiting](https://github.com/ShiMarinho/MachineLearning-FakeNews/wiki/Twitter-Data-Mining#twitter-agreement-policy-and-rate-limiting)<br/>
[Installing Tweepy](https://github.com/ShiMarinho/MachineLearning-FakeNews/wiki/Twitter-Data-Mining#installing-tweepy)<br/>
[The python code](https://github.com/ShiMarinho/MachineLearning-FakeNews/wiki/Twitter-Data-Mining#the-python-code-that-interacts-with-the-twitter-apis)

## Why Twitter data?
« Twitter is a gold mine of data. Unlike other social platforms, almost every user’s tweets are completely public and pullable. This is a huge plus if you’re trying to get a large amount of data to run analytics on. Twitter data is also pretty specific. Twitter’s API allows you to do complex queries like pulling every tweet about a certain topic within the last twenty minutes, or pull a certain user’s non-retweeted tweets.

A simple application of this could be analyzing how your company is received in the general public. You could collect the last 2,000 tweets that mention your company (or any term you like), and run a sentiment analysis algorithm over it.

We can also target users that specifically live in a certain location, which is known as spatial data. Another application of this could be to map the areas on the globe where your company has been mentioned the most.

As you can see, Twitter data can be a large door into the insights of the general public, and how they receive a topic. That, combined with the openness and the generous rate limiting of Twitter’s API, can produce powerful results. » https://www.toptal.com/python/twitter-data-mining-using-python

# Twitter Developer Account
«In order to have access to Twitter data programmatically, we need to create an app that interacts with the Twitter API.» https://marcobonzanini.com/2015/03/02/mining-twitter-data-with-python-part-1/

To use Twitter's API, we have to create a developer account at https://developer.twitter.com/

> As of July 2018, you must apply for a Twitter developer account and be approved before you may create new apps. Once approved, you will be able to create new apps from developer.twitter.com.

1. So I applied for a Twitter developer account filling a form in which I had to explain why we want to use Twitter's API and after some days the account was confirmed.
2. Then I registered a new app in the Twitter developer account:
    - That is just to fill in the Twitter app creation page with a unique name, and a project description and accept the terms and conditions.
    - Once the project (app) was created, on the "Keys and Access Tokens" tab. You are able to see the **API key, API secret key, Access token and Access token secret**. These keys and tokens will be used in our Python code to connect with the Twitter's APIs.

# Twitter Agreement, Policy and Rate Limiting
https://developer.twitter.com/en/developer-terms/agreement-and-policy

https://developer.twitter.com/en/docs/basics/rate-limiting

# Installing Tweepy
« Tweepy is an excellently supported tool for accessing the Twitter API. It supports Python 2.6, 2.7, 3.3, 3.4, 3.5, and 3.6.» https://www.toptal.com/python/twitter-data-mining-using-python

We can install **tweepy** using **pip** from the command line:
> pip is a package management system used to install and manage software packages written in Python

```python
pip install tweepy
```

# The python code that interacts with the Twitter APIs
This code pulls and prints on console the last 10 publications from my Twitter account:

```python
import tweepy

## Authenticating
consumer_key = "0oqDCReCr0oqDCReCr"
consumer_secret = "0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr"
access_token = "0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr"
access_token_secret = "0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr0oqDCReCr"


## Now it's time to create our API object
# Creating the authentication object
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
# Setting your access token and secret
auth.set_access_token(access_token, access_token_secret)
# Creating the API object while passing in auth information
api = tweepy.API(auth)


# Using the API object to get tweets from your timeline, and storing it in a variable called public_tweets
public_tweets = api.home_timeline()
# foreach through all tweets pulled
for tweet in public_tweets:
   # printing the text stored inside the tweet object
   print (tweet.text)
```