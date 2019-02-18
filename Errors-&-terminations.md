BarnOwl is robust in its handling of Internet hiccups ... mainly because its author gets his Internet access from Sprint with their notoriously spotty cellular coverage across Alabama & northwest Florida.  BarnOwl can recover from most BUT NOT ALL Internet problems as you'll see below.

# Terminating errors

## Any account fails to connect at startup
BarnOwl **must** open a connection to Twitter at startup for every account you configure it to handle.  If _any_ account fails to connect, BarnOwl will terminate after writing an error message to its log file.

## Program lacks application tokens
BarnOwl **needs** application tokens in order to work with Twitter's API.  This product is a "case study" and so its author CANNOT supply his application tokens.  You gotta get your own tokens from Twitter.  Take it up with Twitter if you don't like it -- it's their rule.  BarnOwl will terminate after writing an error message to its log file.

## Too many _consecutive_ errors while handling rate limits
BarnOwl can handle errors in Twitter's "rate limits" (see below) but the program will terminate if counts too many errors in a row.  Intermittent connectivity is fine as this error counter resets each time BarnOwl completes a round of duties for _any_ account.

## Program cannot rename a file extension
BarnOwl **requires** permission to rename a file's extension in these situations:
* after reading an `ImmediateTweetsFile` file;
* after reading a `...TweetsFile` file where a daily or day-of-the-week tweet series has finished _and_ the corresponding `...RepeatAtEnd` option is "False";
* after reading an `UnlikeTweetIDsInThisFile` file.

BarnOwl will rename the extension to .NNN, a numeric value.  This does two things: (1) it takes the file out of the lineup so it doesn't get re-processed, and (2) it archives the file in case you want to make adjustments to it and go again.

If it _fails_ to rename the file, BarnOwl will terminate after writing a message to its log file identifying the file it couldn't rename.

# Non-terminating errors

## Unknown error while handling rate limits
BarnOwl can handle Twitter's "rate limits" (except as noted above).  If an unexpected error occurs during this handling process, it will write an error message to its log file.  Such errors can occur on unreliable Internet connections, _e.g._ the author's Sprint wifi hotspot.

## Tweet longer than allowed length
BarnOwl will check the length of a tweet before it tries to send it.  If it exceeds your `MaxTweetLength` value, BarnOwl will write an error message to its log file and move on.

## Twitter flags a duplicate tweet
BarnOwl will write an error message to its log file and move on if Twitter rejects a tweet for duplicating the last tweet.

## Unknown error when sending tweet
BarnOwl will write an error message to its log file and move on if Twitter fails to send a tweet for some unknown reason.

## Unknown error while un-liking a tweet
BarnOwl will write an error message to its log file and move on if it fails for some reason to un-like a tweet.  NOTE: in some (but not all) cases, BarnOwl can get around Twitter's efforts to stop people from un-liking tweets via the API.