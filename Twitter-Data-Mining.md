# Why Twitter data?
« Twitter is a gold mine of data. Unlike other social platforms, almost every user’s tweets are completely public and pullable. This is a huge plus if you’re trying to get a large amount of data to run analytics on. Twitter data is also pretty specific. Twitter’s API allows you to do complex queries like pulling every tweet about a certain topic within the last twenty minutes, or pull a certain user’s non-retweeted tweets.

A simple application of this could be analyzing how your company is received in the general public. You could collect the last 2,000 tweets that mention your company (or any term you like), and run a sentiment analysis algorithm over it.

We can also target users that specifically live in a certain location, which is known as spatial data. Another application of this could be to map the areas on the globe where your company has been mentioned the most.

As you can see, Twitter data can be a large door into the insights of the general public, and how they receive a topic. That, combined with the openness and the generous rate limiting of Twitter’s API, can produce powerful results. » https://www.toptal.com/python/twitter-data-mining-using-python

# Twitter Developer Account
«In order to have access to Twitter data programmatically, we need to create an app that interacts with the Twitter API.» https://marcobonzanini.com/2015/03/02/mining-twitter-data-with-python-part-1/

To use Twitter's API, we have to create a developer account at https://developer.twitter.com/

> `As of July 2018, you must apply for a Twitter developer account and be approved before you may create new apps. Once approved, you will be able to create new apps from developer.twitter.com.`

1. So applied for a Twitter developer account filling a form in which I had to explain why we want to use Twitter's API and after some days the account was confirmed.
2. Then I created a new app in the Twitter developer account:
> 2.1 That is just to fill in the Twitter app creation page with a unique name, a website name, and a project description and accept the terms and conditions.
> 2.2 Once your project (app) has been created, click on the "Keys and Access Tokens" tab. You should now be able to see your consumer secret and consumer key.