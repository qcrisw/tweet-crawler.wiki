# TweetCrawler (Java)

This page contains notes about the various parts of the [TweetCrawler](https://github.com/qcri/tweetCrawler) written in Java.

* This Java-based implementation of a tweet crawler can be used as a reference implementation
* Examples of **app token** and **proxy configuration files** can be found in "TweetsCrawler/src/dist/lib/conf"

## CrawlerConfiguration.java

* Follows the Singleton design pattern (`CrawlerConfiguration`)
* Contains config options for:
  * Input streams
  * Output directory
  * List of Twitter4J engine options
  * Query params (keywords, geolocation ROI)
  * Output data format
  * Output data fields (`Column`)
  * List of proxy servers (`lstProxyServers`)
  * List of access tokens (`lstOAuth`)
  * Tracks to stream (`arrTracks`)
  * Locations to stream from (`arrLocations`)
    * **Note**: `arrLocations` is an array of 2D sub-arrays (each one represents a 2D point)
    * **Note**: `arrLocations` represents an array of geolocation ROIs (rectangles) in the following format: [top-left, bottom-right, top-left, bottom-right, ...]
* Sets up the high-level Twitter4J configuration parameters *for each crawler* (`setupCrawlersConfigurations()`)
* Sets up the list of OAuth access tokens (`loadTwitterTokens()`)
* Sets up & configures the list of proxy servers (`loadProxies()`)
* Initializes each low-level property of the `CrawlerConfiguration` object (`configure()`) based on the values found in the config file (`TWITTER_4J_CONFIG_FILE`)
  * Contains specific configuration for two cases:
    * Streaming API (`Line 607`)
    * Query API (`Line 671`)
  * **Note**: `OUTPUT_COLUMN_FORMAT_SEPARATOR` is the separator used when *reading in* the column names
  * **Note**: `OUTPUT_COLUMN_VALUE_SEPARATOR` is the separator used when *writing out* the column names

## OAuth.java

* Stores the app consumer key, app consumer secret, Twitter access token, and Twitter access token secret (`OAuth`)
* Provides getters/setters & toString methods for the above fields

## Program.java

* Contains the `main` method for the Tweet Crawler program
* Creates and starts up a new thread (`Lines 104-107`) for each configured crawler (`Line 104`)
* The `main` method will execute successfully *only if* we provide *at most* one argument (optional starting Tweet ID: `sinceTweetID`)

## ProxyServer.java

* Contains the host IP address and port associated with each proxy server instance
* Provides getters/setters & toString methods for the above properties

## TweetsCache.java

* Creates a cache of Tweet IDs (`lstTweetIDs`) which is cleared every 15 minutes (`CLEAR_CACHE_THRESHOLD_MINUTES`)
* Provides a `synchronized` method for adding Tweet IDs to the cache (`addTweetID`)
* Provides a method to initialize the Tweet ID cache (`init`)
* Provides a method to check if the cache needs to be cleared (`isClearCache`)
* Provides a method to check if the cache contains a specific Tweet ID (`checkTweetIDinCache`)

## TweetsCrawler.java

* Defines the main `TweetsCrawler` object (constructor + methods) which can run inside of a threaded environment (i.e. `implements Runnable`)
* Defines `OperationMode` enum to support two main Twitter APIs: Search (a.k.a. Query) and Streaming
* Defines an infinite "crawling loop" for collecting tweets from the Search API (`crawlThroughSearch`)
* Defines and registers status listener and creates filtered/non-filtered query for monitoring specific tweet streams (`crawlThroughStreaming`)
* Defines utility functions for serializing raw Twitter Status objects (`dumpStatus`) and writing these strings to the cached tweet log (`writeToStatusLog`)

## Utils.java

* Provides utility functions for reading in config files (`loadResourceFile`), splitting a string based on whitespace (`splitStringOnSpace`), and for formatting a `Date` object as a human-readable string (`dateToString`)