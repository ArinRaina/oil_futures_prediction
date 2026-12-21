# Modeling the effect of headline news on oil Futures
Since the war in the middle east started, oil prices have consistently swung based on the developments in the conflict.
This projects offers a pipeline to determine whether  news headlines can capture the developments in the conflict and by analyzing whether incorporating sentiment analysis on these headlines can improve the forecast of oil futures (Ticker CL=F). 

## Required Libraries
This code is written for Python 3.15

It requires the following libraries:
> pandas
matplotlib
numpy
dotenv
requests
statsmodels
yfinance
vaderSentiment

## Setup
Set up a News API key
1. Go to [newsapi.org](newsapi.org) and get an API key
2. Copy the key into a .env file (see .env.example)

## Project Limitations
I am using the free version of news api, so I have access to very limited data. Because of this, I am limited in the number of articles I can get every day.