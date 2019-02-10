Twitter is a finicky beast -- and we can describe BarnOwl as a finicky beast, too, in that you work with it via text files.  _Things can happen._  Let's troubleshoot your problem!

# Login issues
* Did Twitter lock your account, Rob?  Try to access the account.  If successful, comment out the whole account in BarnOwl.ini and carefully un-comment each line until you find the offending line.

# Length issues
Realize that some lines may be too long if you build tweet files in some automated fashion, _e.g._ you parsed each line from Shakespeare's sonnet #18.  Check the following:
* Is the tweet longer than Twitter's 280-character limit?  Shorten it if you can.
* Is the tweet longer than the `MaxTweetLength` value in [BarnOwl.ini](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#maximum-tweet-length)?  Shorten the tweet if you can.  Or, set the _default_ `MaxTweetLength` value to 280 and override it only for the account(s) that need a smaller value.
* Does the tweet contain one or more long URLs?  Use your favorite URL shortener.

# Duplication issues
Twitter doesn't like duplicate tweets.  Check the following:
* Are you testing BarnOwl and you tried to send the same tweet twice in a row?  **Stop doing that, Rob!**
* Is the tweet identical to the previous tweet you sent _even if you deleted it_?  Change the text so Twitter doesn't flag it as a duplicate of the previous (deleted) tweet.
* Are you using a relatively small random file and BarnOwl randomly sent the same tweet twice in a row?  Send the file sequentially instead.  **Note:** Unix and PowerShell have commands to randomize a text file's content; then you can configure BarnOwl to tweet it sequentially.

# Hashtag issues
* Did you start off with a "#" hashtag in the first character in the tweet?  Set the corresponding `...AllowsComments` option in the [BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) to "False"  to allow hashtags in the first character of a tweet.

# Media upload issues
* Did you use **single**-brackets instead of double-brackets?  See the discussion on [media files in tweets](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets).  Remember: `[[path/to/file1]] [[path/to/file2]] Tweet text here`
* Did you specify a **relative** path? See the discussion on [how BarnOwl determines the relative path for each specified account](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets#absolute--relative-paths).