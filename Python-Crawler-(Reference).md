# Python Crawler (Reference)

These notes apply to a reference implementation of a tweet crawler used by another team at QCRI.

* Code makes use of `tweepy.streaming` module for Twitter Streaming API

## stdlistener.py

* Defines a subclass of `StreamListener` (called `StdOutListener`) which prints out tweets (from the Twitter Streaming API) to `stdout`

## tweetscrawler.py

* Implements a simple "infinite loop" tweet crawler that `filters` the tweet stream to isolate tweets containing the keyword "`qatar`" 