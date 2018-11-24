The `BarnOwl.ini` file initializes many parameters for the overall program and each Twitter account.  Please store it in the same location as BarnOwl.py.

# A word about comments, blank lines, and templates
## Comments
BarnOwl allows **comments** in the files you supply it.  Each comment line begins with a "#" as the _first character_ of a line.  However, Twitter users like to include "#" hashtags in their tweets -- and this can create problems if you wish to use a hashtag at the very start of a tweet!

Consider this example three-line tweets file:
1. `# This is a comment line`
2. `#hashtag in the first character of this tweet`
3. `#hashtag also in the first character of this tweet`

BarnOwl will see both tweets as comments because the "#" appears in the first character.  You can control this behavior by default, or for each account, by setting the appropriate `...AllowComments` value to `True` or `False`, as in:
* `[DEFAULT]`
* `RandomSundayTweetsAllowComments = True`
* `[BibleCryptogram]`
* `RandomSundayTweetsAllowComments = False`

You can also use the appropriate `...Template` option (see below) to place a hashtag in the first position.  For example, you might issue a "follow friend" or "Friday follow" tweet like so:
* `[BibleCryptogram]`
* `RandomFridayTweetsTemplate = #ff {0}`


## Blank lines in tweets
BarnOwl looks at a tweet as a single line in a file but you can start a new line _inside_ a tweet with `\n`.  Use `\n\n` to insert a blank line anywhere in a tweet.  Don't worry: BarnOwl counts `\n` as one character, not two, when it calculates your tweet's total length.


## Templates
BarnOwl constructs tweets based on a **template** that can be unique for each file of tweets you supply.  By default the template is `{0}` which just gets replaced with the tweet it pulls from a given file.  You can surround `{0}` with any text and it will be added to every tweet, as in:
* `[DEFAULT]`
* `RandomDailyTweetsTemplate = {0}`
* `[@BibleCryptogram]`
* `RandomDailyTweetsTemplate = Can you solve today's KJV Bible verse #cryptogram? No letter represents itself:\n\n{0}`

NOTE: the max length for a given tweet will be _reduced_ if you include text in that tweet's template.

_HootSuite cannot yet provide a template feature for its bulk uploads._

# Program defaults
We begin with the default program options.  If you work with just one Twitter account, then this is probably the easiest place to set defaults.  If you work with _multiple_ accounts, you can set different defaults for each account (see below).  You can override any or all of these default values for each Twitter account.
* `[DEFAULT]`

## Application tokens
Twitter requires that BarnOwl users [obtain a pair of developer application codes](https://apps.twitter.com).  This product is part of a case study, _not_ an app in the traditional sense.  Specify your application codes here:
* `ApplicationToken = value`
* `ApplicationSecret = value`

## Account tokens
BarnOwl requires two authorization "tokens" for each account it works with.  You can specify account tokens here if you only use one account.  If BarnOwl will operate with multiple accounts, then you must specify the tokens within each account's default options (see below).
* `OAuthToken = value or blank`
* `OAuthSecret = value or blank`

## Base path for account folders
BarnOwl needs to know the base path where you will store files related to your Twitter account(s).  By default it will look first in the current directory; then it will look in the directory where BarnOwl.py resides; finally it will look for this option.  You can specify the base path here or you can specify a different base path for each account.
* `BasePathForAccountFolders = /path/to/Twitter/accounts`

Let's say we want BarnOwl to work with @BibleCryptogram and @rsnbrgr.  We'll create two folders in the base path **without the @ sign**:
* /path/to/Twitter/accounts/BibleCryptogram
* /path/to/Twitter/accounts/rsnbrgr

You'll see below that it's easy to configure BarnOwl so multiple accounts can share files.  For example, they might all issue a shameless plug on a different day each week using the same tweets file.

## Maximum tweet length
BarnOwl can construct a tweet in various ways.  When it does so, it will make decisions based on a maximum length value.  Twitter _currently_ allows up to 280 characters.  However you might decide to reduce this value.  This may prove useful if you obtain a text file of inspirational quotes but you only want to tweet the short & pithy ones.  If you tell BarnOwl to randomly build tweets from that file, it will skip any lines that push the tweet over this value.
* `MaxTweetLength = 280`

## Random daily tweets
BarnOwl can send a random daily tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option (see above for a full explanation).  You can decide if your tweets file allows comments via the `...AllowComments` option (see above for a full explanation).
* `RandomDailyTweetsFile = daily.txt`
* `RandomDailyTweetsAtThisTime = 0130`
* `RandomDailyTweetsTemplate = {0}`
* `RandomDailyTweetsAllowComments = True`

_HootSuite cannot yet send a random daily tweet for its customers._

## Random day-of-the-week tweets
BarnOwl can send a random tweet on a specific day of the week (Sunday thru Saturday), each day at a different time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option (see above for a full explanation).  You can decide if your tweets file allows comments via the `...AllowComments` option (see above for a full explanation).  Just replace `Sunday` with the appropriate day of the week:
* `RandomSundayTweetsFile = daily.txt`
* `RandomSundayTweetsAtThisTime = 0131`
* `RandomSundayTweetsTemplate = {0}`
* `RandomSundayTweetsAllowComments = True`

Hint: You can set `...TweetsFile` so various days point to the same file, or so multiple accounts point to the same file.  For example, an account might use the same file on both Tuesdays & Saturdays, or multiple accounts might use the same file on Thursdays.

_HootSuite cannot yet send a random day-of-the-week tweet for its customers._

## Random _dated_ tweets
BarnOwl can send a random dated tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  This can prove useful if you want to tweet a "10 YEARS AGO TODAY" series, for example.

Place each tweet on a line of its own in the file in the form of either:
* `yyyy-mm-dd Tweet text`
* `mm-dd Tweet text`
* `dd Tweet text`

If you start a date with its year, BarnOwl will send your tweet on that specific date.  If you start a date with its month, it will tweet on that date every year.  If you supply only the date, then it will tweet on that date every month.  Any `yyyy-mm-dd` tweet(s) **supercede** `mm-dd` tweet(s) which **supercede** `dd` tweet(s) if they fall on the same date.  You can add headers & footers to your tweets via the `...Template` option (see above for a full explanation).
* `RandomDatedTweetsFile = dated.txt`
* `RandomDatedTweetsAtThisTime = 0145`
* `RandomDatedTweetsTemplate = {0}`

NOTE: you _can_ place comments in this file even if you use hashtags at the start of a tweet.

_HootSuite cannot yet send a tweet on a given date monthly or a given date annually._

## Unlike tweets
BarnOwl can "un-like" your tweets after a given number of days.  This may prove useful if you don't want people to see what you **used** to like a long time ago.  Set this option to zero to leave your likes as-is.  If you set it to a positive integer, then BarnOwl will un-like any tweets older than this many days.
* `UnlikeTweetsOlderThanThisManyDays = 0`

BarnOwl can "un-like" tweets from specified accounts.  This may prove useful if your favorite politician or celebrity falls from grace and you just can't live with it.  If you accidentally click "like" on a tweet from them in the future, BarnOwl will un-like it for you.  Put a space between multiple accounts; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `UnlikeTweetsFromTheseAccounts = @example`

BarnOwl can leave untouched the tweets you like from specified accounts.  This may prove useful if, oh, maybe your pesky in-laws expect you to like every photo they ever took of your child and your spouse is a computer programmer who will review your .ini file to make sure you-- hey, you know what?  Never mind.  Put a space between multiple accounts you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `NeverUnlikeTweetsFromTheseAccounts = @SwiftOnSecurity @DwiYork`

If you configure BarnOwl to "un-like" tweets, it will perform the task daily at a time you specify.  This may prove time-consuming, so schedule it when you don't need tweets to go out around that time.  Specify a number in "HHMM" format where "1430" is 2:30 PM local time.
* `UnlikeTweetsAtThisTime = 0100`

BarnOwl can unlike tweets you specify by numeric ID, each on its own line in a text file.  This is useful in situations where Twitter blocks API access to your "ancient" likes.  See this wiki page for full details.
* `UnlikeTweetIDsInThisFile = unlike_these_tweets.txt`

_HootSuite cannot yet un-like tweets for its customers._

This concludes the `[DEFAULTS]` section.  After this comes the account defaults...


# Account defaults
BarnOwl knows which account(s) to work with because they appear in brackets, `e.g.` `[@example]`.  It will process accounts in the order they appear.  Unlike HootSuite, BarnOwl has no limits on the number of accounts you process.

Each account can override _any_ default program option.  This is especially important if you work with multiple accounts.  Place each account name in brackets and list its defaults below it.

You only need to include options that must override a default value.  For example:
* `[@BibleCryptogram]`
* `OAuthToken = value`
* `OAuthSecret = value`
* `RandomDailyTweetsTemplate = Can you solve today's KJV Bible verse #cryptogram? No letter represents itself:\n\n{0}`
* `RandomFridayTweetsAtThisTime = 1200`
* `# We don't want this account to be a narcissist, so...`
* `UnlikeTweetsFromTheseAccounts = @BibleCryptogram`
* 
* `[@rsnbrgr]`
* `OAuthToken = value`
* `OAuthSecret = value`

Here we see @BibleCryptogram gives its two account tokens; it changes one tweet template; it sets the random Friday tweets to go out at noon; and it tells BarnOwl to un-like its own tweets.  @rsnbrgr just gives its two account tokens and accepts the defaults for everything else.

_HootSuite does not yet allow such granular control of defaults for Twitter accounts._