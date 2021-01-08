* ## `/users`
  All `:id` are integers.
  <pre>
   /:id        > GET user info for id (info varies depending on whether user is self)
   /texts      > GET all texts added by user
   /signup     > POST creates user
   /login/:id  > POST log's in user with id (creates authorization for id)
   /logout/:id > POST log's out user with id (needs authorization = id)
   /edit/:id   > POST edit's user info with id (needs authorization = id)
   /delete/:id > POST soft deletes user with id by setting "active" status to FALSE
  </pre>

* ## `/topics`
  All `:id` are either integers. All POST routes require a verified, logged in user authorization.
  <pre>
   /                > GET list of all topics
   /:id             > GET topic info for id/key_name
   /create          > POST creates topic
   /update/:id
   /:id/add_arg     > POST adds argument statement and position relation to topic
   /:id/add_hit_key > POST adds hit_key relationship (and possibly creates hit_key if not present)
  </pre>

* ## `/texts`
  All `:id` are integers. All `topic` are integers for topic id match. <br> All non-GET routes require a verified, logged in user authorization.
  <pre>
   /                   > GET list of all texts that have had an analysis ran with at least one rating done
   /:id                > GET text info for id
   /:id/profile/:topic > GET generated profile (see below) information for the text by the topic 
                         from the hits and associated ratings 
   /upload             > POST creates text
   /upload/:id         > POST edits text (if not "locked," which occurs on first analysis run)
   /delete/:id         > DELETE (not available once "locked")
   /:id/add/:topic     > POST scans text with topic's hit_keys and creates hits 
                         (first run locks text from editing/deletion)
   /:id/add_hit        > POST to add custom_key hit to text
   /:id/group/:hit     > PATCH to create hit group relations (body passes array content of other 
                         hit id's to group under the path :hit id )
   /:id/rate/:hit      > POST create ratings for the hit to build profile
  </pre>

  A text's **profile** is generated based on the topic, using hits and associated ratings to the topic's <br> arguments and position relation to that argument. It returns the following information related to the text:
    * % of words related to hits vs. total text word count (i.e. texts.word_count / sum(hits.word_count ))
    * Pro-Support 
       * Count of positive ratings made for "support" arguments
       * % Averaged rating of positive values of "support" argument ratings
    * Pro-Rebut 
       * Count of negative ratings made for "rebut" arguments
       * % Averaged rating of negative values of "rebut" argument ratings
    * Con-Support 
       * Count of negative ratings made for "support" arguments
       * % Averaged rating of negative values of "support" argument ratings
    * Con-Rebut 
       * Count of positive ratings made for "rebut" arguments
       * % Averaged rating of positive values of "rebut" argument ratings


