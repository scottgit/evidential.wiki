What follows is a list of features that either are, or are planned to be, implemented to achieve a minimum viable product.

### 1. Users
   * Sign up, login, logout, edit, and (soft) delete account
      * Allow multiple of the same names for users
      * Unique email
      * Accommodate future expansion of a "verified" user status
   * Automated demo guest login to try the site out
   * Only logged in users can
      * Create/Edit texts
      * Create/Edit claims, and associated arguments and hit keys
      * Analyze/Rate texts
### 2. Texts
   * Logged in users can upload to add texts and conditionally delete/edit (i.e. modify directly) texts
      * A "title"
      * Some "content" that is the text itself
      * A "word_count" of the content
      * A "source" url for the original upload of the text
      * Text that has been analyzed (see _Hits _below) becomes "locked", and cannot be edited or deleted
### 3. Claims
   * Logged in users can create and edit claims
      * A unique "assertion" 
      * Some optional "notes" to further describe anything needed about the claim
      * Connections to a series of *hit_keys* (at least one is mandatory)
      * Connections to a series of _arguments_
         - At least 1 in a "support" relation to the claim
         - At least 1 in a "rebut" relation to the claim
### 4. Arguments
   * Logged in users can (initially "must") add an _argument_ "statement" related to the _claim_
      * Statements should be expressed in a positive form (i.e. not using negation words; it should express what it argues for, not against)
      * Statements are best short and focused
### 5. Positions
   * Logged in users define a claim's _position_ in "relation" to a selected _argument_ 
   * Two values allowed: "support" or "rebut" (no relation is considered "neutral")
### 6. Hit_keys
   * Logged in users can (initially "must") add *hit_keys* linked to _claims_
   * Keys are made either
      * At claim creation
      * During text analysis
### 7. Hits
   * Logged in users can apply a claim to a text to analyze a text and generate _hits_ from the *hit_keys*
   * A mandatory "location" in the text that the hit applies to (normally the match to the *hit_key*)
   * A "word_count" of the words for the key (or key's "group")
   * An optional "custom_key" can be set for the text (a manual selection applied as a _hit_ that is not being added as a *hit_key*; used for making sentences/paragraphs into a singular "hit" for analysis)
   * An optional "grouped_id" can be set to group with another hit as the master.
### 8. Ratings (Analysis)
   * Store's a particular _hit_'s rating in relation to an _argument_
   * Ratings are between +/- 100 (default to zero until set otherwise), giving four combinations in two categories:
      * Positive support of the _claim_
         * A positive rating of a "support" argument = the hit attempts to make a case for an _argument_ "statement" that is in favor of the _claim_
         * A negative rating of a "rebut" argument = the hit attempts to counter an _argument_ "statement" that is **not** in favor of the _claim_
      * Negative support of the _claim_
         * A positive rating of a "rebut" argument = the hit attempts to make a case for an _argument_ "statement" that is **not** in favor of the _claim_
         * A negative rating of a "support" argument = the hit attempts to counter an _argument_ "statement" that is in favor of the _claim_
### 9. Misc
   * Splash/landing page
   * About link
   * Favicon
   * Clear out any publicly readable console.logs/errors
### 10. Hosting on Heroku
### 11. Production README
   * Brief explanation of what the app is and does
   * How to start development environment
   * Technologies used
   * Link to live site
   * Link to Wiki docs
   * Discussion of two features that show off the technical abilities
   * Discussion of both challenges faced and solutions to them
   * Code snippets to highlight the best code

  
