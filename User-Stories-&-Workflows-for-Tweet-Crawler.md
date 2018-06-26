This page provides a space to brainstorm possible user stories (& workflows) for the Tweet Crawler project.

**Note**: The features and workflows listed on this page are *tentative* and are subject to change at any time.

* User wants to live-stream tweets about a particular topic of interest (high-urgency streaming)
  1. Front-end contacts API
  2. API creates a `filter` streaming crawler for topic of interest
  3. `filter` streaming crawler saves results to database
  4. `filter` streaming crawler sends results to front-end
  5. Front-end displays live feed of incoming tweets

* User wants to set up an "asynchronous monitor" keyed on a topic of interest (low-urgency streaming)
  1. Front-end contacts API
  2. API creates a `filter` streaming crawler for topic of interest
  3. `filter` streaming crawler saves results to database
  4. API schedules updates to be sent to User every N hours/days/months/etc.
  5. Front-end informs User of successful operation

* User wants to manually search for all tweets about a topic of interest (on-demand search)
  1. Front-end contacts API
  2. API creates a `filter` streaming crawler for topic of interest (get latest tweets)
  3. `filter` streaming crawler saves results to database
  4. API checks if anyone has searched for this topic before (get historical tweets):
      - If YES, then ???
      - If NO, then...
        1. API creates a `search` REST crawler (for data from last 7 days)
        2. `search` ???
        3. ???