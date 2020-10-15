## Retweets
_HootSuite cannot send a retweet as part of a random choice_

BarnOwl can retweet given only the tweet's ID, which is that long number at the end of a tweet URL.  You can do this in an immediate tweet; in a sequential or random daily tweet file; in a sequential or random day-of-the-week tweet file; or in a dated tweet file.

BarnOwl studies a tweet line to see if it contains _only_ an integer value.  A retweet in a dated tweet file will look like this:
* `2021-09-11 1314520816919482369`

Whereas a retweet in an immediate tweet file or in a random or sequential daily or day-of-week tweet file will look like this:
* `1313071262135209986`

### What if you need to tweet _just_ an integer?
Tweets from the earliest days take on **very low values** such as [this famous tweet from @jack](https://twitter.com/jack/status/20). BarnOwl therefore doesn't care how large or small the integer is: if a tweet line contains only an integer, it will attempt to retweet it...

...but BarnOwl exists to teach HootSuite a lesson, so _of course_ we can change this behavior!

The `...AllowRetweetID` option in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) gives you granular control over how BarnOwl perceives a tweet line containing only an integer.  The default is set to "True" which tells BarnOwl to view a lone integer as a retweet ID, but you can specify "False" in BarnOwl.ini for any specific tweet file under any specific account, like so:
* `[@rsnbrgr]`
* `SequentialWednesdayTweetsFile = OneTimePads.txt`
* `SequentialWednesdayTweetsAllowRetweetID = False`

Please note: you **DON'T** need to set an `...AllowRetweetID` option if your tweet includes text before or after an integer.

## Quote-tweets

BarnOwl treats quote-tweets, _aka_ "QTs," just like a regular tweet.  Specify the whole URL for the tweet you wish to cite (usually at the end) like so:
* `If you click on the tweet below in your browser, and you look at the URL, you'll see this tweet has an insanely low ID of 20: https://twitter.com/jack/status/20`

The length of a **contemporary tweet URL** will consume ~55 characters of your total tweet length; a tweet photo URL will consume ~64 characters.  Consider using a URL shortener if you need more room to make a statement in your tweet.