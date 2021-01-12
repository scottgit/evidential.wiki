## All routes are prefixed with `/api`

* ## `/auth`
  All routes that deal with login and or _modifying _user information pass through the authorization route
  <pre>
   /             > (ROOT) GET user authentication information if route is protected
   /signup       > POST creates user (then log's them in)
   /login        > POST log's in user (creates authorization for id)
   /logout       > POST log's out user (needs authorization)
   /edit         > POST edit's user info (needs authorization)
   /deactivate   > POST soft deletes user by setting "deleted" status to TRUE, then log's them out
   /unauthorized > GET default if user is not authorized for that route
  </pre>

* ## `/users`
  All `:id` are integers.
  <pre>
   /     > (ROOT) GET list of all users that includes publicly available information only
   /:id  > GET user info for id (info varies depending on whether :id matches current authorized user)
  </pre>

* ## `/claims`
  All `:id` and `:claim` are integers for id's. All POST routes require a verified, logged in user authorization.
  <pre>
   /                > GET list of all claims
   /:id             > GET claim info for id/key_name
   /create          > POST creates claim
   /update/:id
   /:id/add_arg     > POST adds argument statement and position relation to claim
   /:id/add_hit_key > POST adds hit_key relationship (and possibly creates hit_key if not present)
  </pre>

* ## `/texts`
  All `:id` are integers. All `claim` are integers for claim id match. <br> All non-GET routes require a verified, logged in user authorization.
  <pre>
   /                   > GET list of all texts that have had an analysis ran with at least one rating done
   /:id                > GET text info for id
   /:id/profile/:claim > GET generated profile (see below) information for the text by the claim
                         from the hits and associated ratings 
   /upload             > POST creates text
   /upload/:id         > POST edits text (if not "locked," which occurs on first analysis run)
   /delete/:id         > DELETE (not available once "locked")
   /:id/analyze/:claim > POST scans text with claim's hit_keys and creates hits 
                         (first run locks text from editing/deletion)
   /:id/add_hit        > POST to add custom_key hit to text
   /:id/group/:hit     > PATCH to create hit group relations (body passes array content of other 
                         hit id's to group under the path :hit id )
   /:id/rate/:hit      > POST create ratings for the hit to build profile
  </pre>

  A text's **profile** is generated based on the claim, using hits and associated ratings to the claim's <br> arguments and position relation to that argument. It returns the following information related to the text:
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


