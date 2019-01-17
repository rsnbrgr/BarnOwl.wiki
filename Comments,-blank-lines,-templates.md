# Comments
BarnOwl allows **comments** in the files you supply it.  Each comment line begins with a "#" as the _first character_ of a line.  However, Twitter users like to include "#" hashtags in their tweets -- so this can create problems if you wish to use a hashtag at the very start of a tweet!

Consider this example three-line tweets file:
1. `# This is a comment line`
2. `#hashtag in the first character of this tweet`
3. `#hashtag also in the first character of this tweet`

BarnOwl will see both tweets as comments because the "#" appears in the first character.

You can **control** this behavior by default, or for each account, by setting the appropriate `...AllowComments` value to `True` or `False`, as in:
* `[DEFAULT]`
* `RandomSundayTweetsAllowComments = True`
* `[@QuoteCryptogram]`
* `RandomSundayTweetsAllowComments = False`

You can also use the appropriate `...Template` option (see below) to place a hashtag in the first position.  For example, you might issue a "follow friend" or "Friday follow" tweet like so:
* `[@QuoteCryptogram]`
* `RandomFridayTweetsTemplate = #ff {text}`


# Blank lines in tweets
BarnOwl looks at a tweet as a single line in a file but you can start a new line _inside_ a tweet with `\n`.  Use `\n\n` to insert a blank line anywhere in a tweet.  Don't worry: BarnOwl counts `\n` as one character, not two, when it calculates your tweet's total length.

* `Can't resist the thought\nof SPAM e-mail with haiku.\nI flood your mailbox!\n\nhttp://web.mit.edu/jync/www/spam/5901-6000.html`


# Templates
BarnOwl constructs tweets based on a **template** that can be unique for each file of tweets you supply.  A default template contains `{text}` which just gets replaced with the tweet it pulls from a given file.  You can surround `{text}` with any text and it will be added to every tweet, as in:
* `[DEFAULT]`
* `RandomDailyTweetsTemplate = {text}`
* `[@QuoteCryptogram]`
* `RandomDailyTweetsTemplate = Can you solve today's famous quote #cryptogram? No letter represents itself:\n\n{textThe `BarnOwl.ini` file initializes many parameters for the overall program and for each Twitter account.  Please store it in the same location as `BarnOwl.py`.  This file allows for [comments and blank lines](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates).

# Program defaults
We begin with the default program options.  You can **override** any or all of these default values for **each** Twitter account BarnOwl processes ([see below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides)).
* `[DEFAULT]`

## Tokens
Twitter requires four _tokens_ to verify both your application and your account access.

### Application tokens
Twitter requires that BarnOwl users [obtain a pair of developer application codes](https://apps.twitter.com).  This product is part of a case study, _not_ an app in the traditional sense -- so you'll need to specify your own application codes here:
* `ApplicationToken = value`
* `ApplicationSecret = value`

### Account tokens
BarnOwl requires two authorization "tokens" for each account it works with.  If BarnOwl will operate with multiple accounts, then you _must_ specify the tokens within each account's options (see below).
* `OAuthToken = value or blank`
* `OAuthSecret = value or blank`

**ADVICE:** don't touch these default `OAuth..` values.  You should _override them_ for each account.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

## Control options
### Base path for account folders
BarnOwl needs to know the base path where you will store files related to your Twitter account(s).  By default it will look first in the current directory; then it will look in the directory where BarnOwl.py resides; finally it will look for this option.  You can specify the base path here or you can specify a different base path for each account.
* `BasePathForAccountFolders = /path/to/Twitter/accounts`

**ADVICE:** You can _override it_ for an account(s) that resides in a special location, _e.g._ a shared folder for team collaborations.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

Let's say we want BarnOwl to work with @QuoteCryptogram and @rsnbrgr.  We'll create two folders in the base path **without the @ sign**:
* /path/to/Twitter/accounts/QuoteCryptogram
* /path/to/Twitter/accounts/rsnbrgr

You'll see below that it's easy to configure BarnOwl so multiple accounts can share files.  For example, they might all issue a shameless plug on a different day each week using the same tweets file.

### Maximum tweet length
BarnOwl can construct a tweet in various ways.  When it does so, it will make decisions based on a maximum length value.  Twitter _currently_ allows up to 280 characters but you might decide to reduce this value for certain account(s).  This may prove useful if you obtain a text file of inspirational quotes but you only want to tweet the short & pithy ones.  If you tell BarnOwl to randomly build tweets from that file, it will skip any lines that push the tweet over this value.
* `MaxTweetLength = 280`

**ADVICE:** don't touch this default `MaxTweetLength` value.  You can _override it_ for the specific account(s) that need a smaller value.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

### Testing options
BarnOwl operates in an _endless loop_ to perform a "round of duties" at the start of each minute for all configured Twitter accounts.  But you may want to perform tests on the tweet files you develop or the code you modify.  You can make BarnOwl terminate after performing one round of duties by setting this option to "True":
* `StopAfterOneRoundOfDuties = False`

## Tweet controls
**ADVICE:** only change these default values if you want to apply them to every account.  (For example, a German speaker might change "friday.txt" to "freitag.txt".)  Otherwise you can _override them_ as needed for any particular account.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

### Immediate tweets
BarnOwl can of course send tweet(s) immediately from a file you specify.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  You can decide if your tweets file allows comments via the `...AllowComments` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for details).
* `ImmediateTweetsFile = immediate.txt`
* `ImmediateTweetsTemplate = {text}`
* `ImmediateTweetsAllowComments = True`

BarnOwl can "thread" multiple immediate tweets in a file as a series of replies.  If you set this to "False", then multiple immediate tweets in a file will go out each as its own independent status, not as a reply or as a thread.
* `ImmediateTweetsAreThreaded = True`

_HootSuite cannot yet send tweets as a thread for its customers_

BarnOwl can make immediate tweets reply to another tweet by its ID number which you can find at the end of its URL.  This may prove useful if, say, you want all "Friday" tweets to be a reply to some "master" tweet for a series.  **NOTE:** if you set this value AND you choose to thread multiple immediate tweets, then the first tweet will be a reply to the ID number and subsequent tweets in the immediate file will "thread" from the first tweet in the file.
* `ImmediateTweetsReplyToID = 0`

**IMPORTANT:** if you set this value to a tweet ID number, then you _must_ begin your first immediate tweet with the Twitter handle (usually your own) that created the tweet.

BarnOwl can _avoid_ certain lines in a tweet file if they contain one or more strings in the tweet.  Likewise, it can _require_ lines in a tweet file to contain one or more strings in the tweet.  This may prove useful if, say, you want to make sure your tweets never include a swear word.  Place each string on a line of its own; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `ImmediateTweetsAvoidStrings =`
* `ImmediateTweetsRequireStrings =`

**Logic:** BarnOwl will not send it a tweet if it contains _any_ of the avoidance string you specify. It will only send a tweet that contains _every_ required string you specify.

### Random daily tweets
BarnOwl can send a random daily tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  You can decide if your tweets file allows comments via the `...AllowComments` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for details).
* `RandomDailyTweetsFile = random_daily.txt`
* `RandomDailyTweetsAtThisTime = 0130`
* `RandomDailyTweetsTemplate = {text}`
* `RandomDailyTweetsAllowComments = True`

_HootSuite cannot yet send a random daily tweet for its customers_

BarnOwl can "thread" multiple daily tweets in a file as a series of replies.  If you set this to "False", then multiple daily tweets in a file will go out each as its own independent status, not as a reply or as a thread.
* `RandomDailyTweetsAreThreaded = True`

_HootSuite cannot yet send tweets as a thread for its customers_

BarnOwl can make daily tweets reply to another tweet by its ID number which you can find at the end of its URL.  This may prove useful if, say, you want all daily tweets to be a reply to some "master" tweet for a series.  **NOTE:** if you set this value AND you choose to thread multiple daily tweets, then the first tweet will be a reply to the ID number and subsequent tweets in the daily file will "thread" from the first tweet in the file.
* `RandomDailyTweetsReplyToID = 0`

**IMPORTANT:** if you set this value to a tweet ID number, then you _must_ begin your first immediate tweet with the Twitter handle (usually your own) that created the tweet.

BarnOwl can _avoid_ certain lines in a random daily tweet file if they contain one or more strings in the tweet.  Likewise, it can _require_ lines in a random daily tweet file to contain one or more strings in the tweet.  This may prove useful if, say, you want to make sure your tweets never include a swear word.  Place each string on a line of its own; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `RandomDailyTweetsAvoidStrings =`
* `RandomDailyTweetsRequireStrings =`

**Logic:** BarnOwl will not send it a tweet if it contains _any_ of the avoidance string you specify. It will only send a tweet that contains _every_ required string you specify.

### Sequential daily tweets
Sequential daily tweets operate like random daily tweets except that BarnOwl keeps track of the last line it processed so it can tweet the file in order.  The option names all begin with `Sequential...`.
* `SequentialDailyTweetsFile = sequential_daily.txt`
* `SequentialDailyTweetsAtThisTime = 0140`
* `SequentialDailyTweetsTemplate = {text}`
* `SequentialDailyTweetsAllowComments = True`
* `SequentialDailyTweetsAreThreaded = True`
* `SequentialDailyTweetsReplyToID = 0`
* `SequentialDailyTweetsAvoidStrings =`
* `SequentialDailyTweetsRequireStrings =`

Sequential daily tweets have an extra option to _restart_ the series when BarnOwl reaches the end.  Set this value to "True" if you want it to repeat; set it to "False" if it is a one-time series of sequential tweets:
* `SequentialDailyTweetsRestartAtEnd = False`

### Random day-of-the-week tweets
BarnOwl can send a random tweet on a specific day of the week (Sunday thru Saturday), each day at a different time of your choosing.  Each of the options works the same as for random daily tweets (see above) except the option's name specifies the day of the week in place of `daily...`, _e.g._:
* `RandomSundayTweetsFile = random_sunday.txt`
* `RandomSundayTweetsAtThisTime = 0131`
* `RandomSundayTweetsTemplate = {text}`
* `RandomSundayTweetsAllowComments = True`
* `RandomSundayTweetsAreThreaded = True`
* `RandomSundayTweetsReplyToID = 0`
* `RandomSundayTweetsAvoidStrings =`
* `RandomSundayTweetsRequireStrings =`

**Hint:** You can set `...TweetsFile` so various days point to the same file, or so multiple accounts point to the same file.  For example, an account might use the same file on both Tuesdays & Saturdays, or multiple accounts might use the same file on Thursdays.

_HootSuite cannot yet send random day-of-the-week tweets for its customers_

### Sequential day-of-the-week tweets
BarnOwl can send an ordered series of tweets on a specific day of the week (Sunday thru Saturday), each day at a different time of your choosing.  Each of the options works the same as for random day-of-the-week tweets (see above) except the option's name begins with `Sequential...`, _e.g._:
* `SequentialSundayTweetsFile = sequential_sunday.txt`
* `SequentialSundayTweetsAtThisTime = 0131`
* `SequentialSundayTweetsTemplate = {text}`
* `SequentialSundayTweetsAllowComments = True`
* `SequentialSundayTweetsAreThreaded = True`
* `SequentialSundayTweetsReplyToID = 0`
* `SequentialSundayTweetsAvoidStrings =`
* `SequentialSundayTweetsRequireStrings =`
* `SequentialSundayTweetsRestartAtEnd = False`

**Hint:** You can set `...TweetsFile` so various days point to the same file, or so multiple accounts point to the same file.  For example, an account might use the same file on both Tuesdays & Saturdays, or multiple accounts might use the same file on Thursdays.

_HootSuite cannot yet send a sequence of day-of-the-week tweets for its customers_

### _Dated_ tweets
BarnOwl can send a dated tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  This can prove useful if you want to tweet a "10 YEARS AGO TODAY" series, for example.

Place each tweet on a line of its own in the file in the form of either:
* `yyyy-mm-dd Tweet text`
* `mm-dd Tweet text`
* `dd Tweet text`

If you start a date with its year, BarnOwl will send your tweet on that specific date.  If you start a date with its month, it will tweet on that date every year.  If you supply only the date, then it will tweet on that date every month.  Any `yyyy-mm-dd` tweet(s) **supercede** `mm-dd` tweet(s) which **supercede** `dd` tweet(s) if they fall on the same date.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).
* `DatedTweetsFile = dated.txt`
* `DatedTweetsAtThisTime = 0150`
* `DatedTweetsTemplate = {text}`

NOTE: you _can_ place [comments](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) in this file even if you use hashtags at the start of a tweet.

_HootSuite cannot yet send a tweet on a given date monthly or a given date annually_

## Unlike tweets
BarnOwl can "un-like" your tweets after a given number of days.  This may prove useful if you don't want people to see what you **used** to like a long time ago.  Set this option to zero to leave your likes as-is.  If you set it to a positive integer, then BarnOwl will un-like any tweets older than this many days.
* `UnlikeTweetsOlderThanThisManyDays = 0`

BarnOwl can "un-like" tweets from specified accounts.  This may prove useful if your favorite politician or celebrity falls from grace and you just can't live with it.  If you accidentally click "like" on a tweet from them in the future, BarnOwl will un-like it for you.  Put a space between multiple accounts; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `UnlikeTweetsFromTheseAccounts = @example`

BarnOwl can leave untouched the tweets you like from specified accounts.  This may prove useful if, oh, maybe your pesky in-laws expect you to like every photo they ever took of your kids but your spouse is a computer programmer who will review your .ini file to make sure you-- hey, you know what?  Never mind.  Put a space between multiple accounts; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `NeverUnlikeTweetsFromTheseAccounts = @SwiftOnSecurity @DwiYork`

If you configure BarnOwl to "un-like" tweets, it will perform the task daily at a time you specify.  This may prove time-consuming, so schedule it when you don't need tweets to go out around that time.  Specify a number in "HHMM" format where "1430" is 2:30 PM local time.
* `UnlikeTweetsAtThisTime = 0100`

BarnOwl can unlike tweets you specify by numeric ID, each on its own line in a text file.  This is useful in situations where Twitter blocks API access to your "ancient" likes.  See this wiki page for full details.
* `UnlikeTweetIDsInThisFile = unlike_these_tweets.txt`

_HootSuite cannot yet un-like tweets for its customers_

This concludes the `[DEFAULTS]` section.  After this comes the account defaults...


# Account defaults / overrides
BarnOwl knows which account(s) to work with because they appear in brackets, `e.g.` `[@example]`.  It will process accounts in the order they appear.  BarnOwl has no limit on the number of accounts you process.

_HootSuite limits the number of accounts based on what a customer will pay_

Each account can override _any_ default program option.  This is especially important if you work with multiple accounts.  Place each account name in brackets and list any override values below it.

**ADVICE:** don't touch the default values.  Each account only needs to include options that must _override_ a default value.  For example:
* `[@QuoteCryptogram]`
* `OAuthToken = value`
* `OAuthSecret = value`
* `# We want pithy quotes for this account, so reduce the max tweet length...`
* `MaxTweetLength = 210`
* `RandomDailyTweetsTemplate = Can you solve today's famous quote #cryptogram? No letter represents itself:\n\n{text}`
* `RandomFridayTweetsAtThisTime = 1200`
* `# We don't want this account to be a narcissist, so...`
* `UnlikeTweetsFromTheseAccounts = @QuoteCryptogram`}`

NOTE: the max length for a given tweet includes any text in that tweet's template.

_HootSuite cannot yet provide a template feature for its bulk uploads_

## Security decision for templates
[Python PEP 3101](https://www.python.org/dev/peps/pep-3101/#id29) discusses the "security considerations" for the type of string formatting used for the `...Template` options.  BarnOwl's author has considered this.

BarnOwl **trusts** the template formatting commands you specify in the .ini file.  This gives you the _power_ to decide where to insert a tweet within the template -- _plus_ you can take full advantage of other features in Python's `string.format()` method if (repeat: "if") you know the language.  But you must restart the program if you change a template; BarnOwl provides no mechanism to change templates on-the-fly.

BarnOwl **disregards** formatting commands (and every other type of command) in the text of a tweet.  This gives you the _security_ to write or append to tweet files on-the-fly; you don't need to restart the program.  For example, you might [scrape the Dow Jones index each day at the closing bell](https://stackoverflow.com/questions/26790955/scraping-yahoo-finance-for-dow-index-in-python) and write it to an immediate.txt file located on a shared drive.  If by some chance a dangerous über-hacker coworker injected a cyber pathogen into your text, it would go out as ... well, _plain ol' text_.