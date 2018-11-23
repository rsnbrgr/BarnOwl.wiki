# Errors & terminations
BarnOwl is robust in its handling of Internet hiccups ... mainly because its author gets his Internet access from Sprint with their notoriously spotty cellular coverage across Alabama & northwest Florida.  BarnOwl can recover from most BUT NOT ALL Internet problems as you'll see below.

## Terminating errors

### Any account fails to connect at startup
BarnOwl _must_ open a connection to Twitter at startup for every account you configure it to handle.  If _any_ account fails to connect, BarnOwl will write an error message to its log file and terminate.  Linux users can run the ./repeat_BarnOwl script if their Internet service proves unreliable.

### Program lacks application tokens
BarnOwl _needs_ application tokens in order to work with Twitter's API.  This product is a "case study" and so its author CANNOT supply his application tokens.  You gotta get your own tokens from Twitter.  Take it up with Twitter if you don't like it -- it's their rule.  BarnOwl will write an error message to its log file and terminate.

### Unknown error while handling rate limits
BarnOwl can handle Twitter's "rate limits."  But if an unexpected error occurs during this handling process, it will write an error message to its log file and terminate.  Linux users can run the ./repeat_BarnOwl script if their Internet service proves unreliable.

### Unknown value for day of the week
BarnOwl can send tweets on a specific day of the week, _e.g._ every Sunday.  If for some reason it encounters a bizarre value for the day of the week, it will write an error message to its log file and terminate.


## Non-terminating errors

### Doesn't send tweets longer than allowed length
BarnOwl will check the length of a tweet before it tries to send it.  If it exceeds your `MaxTweetLength` value, BarnOwl will write an error message to its log file and move on.

### Twitter calls duplicate tweet
BarnOwl will write an error message to its log file and move on if Twitter rejects a tweet if it duplicates the last tweet.

### Unknown error when sending tweet
BarnOwl will write an error message to its log file and move on if Twitter fails to send a tweet for some unknown reason.

### Unknown error while un-liking a tweet
BarnOwl will write an error message to its log file and move on if it fails for some reason to un-like a tweet.  NOTE: in some (but not all) cases, BarnOwl can get around Twitter's efforts to stop people from un-liking tweets via the API.