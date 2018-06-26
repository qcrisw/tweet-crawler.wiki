# Twitter API

This page contains various pieces of information about the Twitter API.

It's intended to serve as a quick, high-level overview of the *Basics* section found in the official [Twitter docs](https://developer.twitter.com/en/docs).

## Endpoint Tiers

### Basic

* Free, limited access to...
  * REST API
  * Streaming API

### Enterprise

* Paid, privileged access to...
  * Filtered Firehose API
  * Historical API
  * Engagement API

### Premium
* Pay-as-you-go Enterprise access

## Twitter App Development Workflow

1. Create a "Twitter app"
2. Start using Twitter REST and Streaming APIs
    * Two options for API use:
      * Direct HTTP requests
      * Language-specific SDKs (Python, Java, etc.) (*recommended*)

## Twitter Data Objects

* Tweet object
  * "Basic atomic building block for all things Twitter"
  * Contains data (text, media, user, etc.) for an individual tweet
* User object
  * "Public Twitter account metadata and describes the author of the Tweet"
* Entities object
  * "Common Tweet elements such as hashtags, urls, mentions, and polls"
* Extended Entities object
  * "Native media [...] you can 'attach' while composing a Tweet"
  * "This includes up to four photos, or a single video or animated GIF"
* Geospatial object
  * "Users have the option to geotag their Tweet with an exact location or a Twitter place"

## Authentication (& Authorization)

* "Twitter uses OAuth to provide access to its APIs" (Secure & Standard)
* "Most developers will not need to work with the details of OAuth, since the Twitter Client Libraries already implement the protocol"

### Auth Models
* User Authentication
  * "App acts on behalf of the user, as the user"
  * **Requires**: Consumer key and Secret for your app
  * **Requires**: Access token and Access token secret for the user
* App-only Authentication
  * "App makes API requests on its own behalf, without the user context"
  * Enables access to public information, tweets, and lists
  * **Requires**: Consumer key and Secret for your app
  * **Requires**: Bearer token

## Rate Limits
* User Auth is preferable (higher limits) over App Auth *except* when dealing with Tweets and Retweets
* **Recommendation**: Use the App Auth limit pool as a backup when the User Auth limit pool has been exhausted 