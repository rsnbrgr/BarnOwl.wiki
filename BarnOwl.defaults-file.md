The `BarnOwl.defaults` file initializes **all** program-level parameters.  Please store it in the same location as `BarnOwl.py`.  This file allows for [comments and blank lines](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates).

This file is LONG: it contains nearly **30,000 lines** of parameters with their settings.  Why?  Because unlike HootSuite, you can change ALL of BarnOwl's default behaviors if you wish!

Some of these parameters originally appeared in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).  However, the introduction of the `DailyDatedSuffixRange` option (see below) created far too many new parameters; everything _had_ to move into a default file.  As a bonus, it streamlined `BarnOwl.ini` and the two files now complement each other:
* `BarnOwl.defaults` _specifies_ the default parameters
* `BarnOwl.ini` _overrides_ the default parameters

# Program defaults
All of these parameters set default options in the `[DEFAULT]` section of the configuration file.  Use [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) to **override** any or all of these default values for **each** Twitter account BarnOwl will process.

## Tokens
Twitter requires two _application_ tokens to identify the BarnOwl application plus two _account_ tokens for each Twitter account you wish to process.  `BarnOwl.defaults` creates all four parameters with blank values in the `[DEFAULT]` section.  You should **override** these defaults in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides).

### Application tokens
Twitter requires that BarnOwl users [obtain a pair of developer application codes](https://apps.twitter.com).  This product is part of a case study, _not_ an app in the traditional sense -- so you'll need to specify your own application codes.  Override these default values in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file):
* `ApplicationToken = value`
* `ApplicationSecret = value`

### Account tokens
BarnOwl requires two authorization "tokens" for each account it works with.  If BarnOwl will operate with multiple accounts, then you _must_ specify the tokens within each account's options (see below).
* `OAuthToken = value`
* `OAuthSecret = value`

**ADVICE:** _Override_ these parameters in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) for each account you create, even if it's for just one account.

## Control options
### Base path for account folders
BarnOwl must know the base path where you will store files related to your Twitter account(s).  By default it will look first in the current directory; then it will look in the directory where BarnOwl.py resides; finally it will look for this option.  You can specify the base path here or you can specify a different base path for each account.
* `BasePathForAccountFolders = /path/to/Twitter/accounts`

**ADVICE:** _Override_ this parameter in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) even if it's just for one account.

### Maximum tweet length
BarnOwl can construct a tweet in various ways.  When it does so, it will make decisions based on a maximum length value.  Twitter _currently_ allows up to 280 characters but you might decide to reduce this value for certain account(s).  This may prove useful if you obtain a text file of inspirational quotes but you only want to tweet the short & pithy ones.  If you tell BarnOwl to randomly build tweets from that file, it will skip any lines that push the tweet over this value.
* `MaxTweetLength = 280`

**ADVICE:** don't touch this default `MaxTweetLength` value.  You can _override it_ for specific account(s) or tweet files that need a smaller value.  See [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details.

## Suffix range
BarnOwl provides flexibility for immediate, dated, daily, and day-of-the-week tweets whether random or sequential.  But in some cases you might want, say, _multiple_ random Wednesday tweet files or _multiple_ dated tweet files for a specific Twitter account.  BarnOwl provides a special parameter to give you this flexibility:
* `iddwrsSuffixRange = 99`

TRIVIA: "iddwrs" stands for Immediate, Dated, Daily, Weekday, Random, Sequential.

In essence, this suffix range gives you a specific type of tweet file _plus 99 suffixed_ files for a total of 100.  Every one of the immediate, daily, day-of-the-week, and dated tweet parameters can be suffixed to provide full granular control over any tweet series you wish to create.  We'll discuss this below in more detail.

**Each type of tweet file plus its default 99 suffixes** gives you up to 100 different files to work with.  Each Twitter account BarnOwl processes can handle up to 1,800 different tweet filenames, each with their own associated parameters:
* 100 different immediate tweet files
* 100 different dated tweet files
* 100 different random daily tweet files
* 100 different sequential daily files
* 700 different random Sunday-Saturday tweet files
* 700 different sequential Sunday-Saturday tweet files

This means you can create various "tweet series" for each of your products, each of your high-profile employees, each of your hobbies, each of your kids -- for each account BarnOwl processes.  And yes, we'll discuss it below in more detail.

THIS IS THE **ONLY** PARAMETER YOU MUST CHANGE IN `BarnOwl.defaults`.  If you wish to _reduce_ it, that's fine ... but if you wish to _increase_ it, you must also add the appropriate suffixed parameters to this file.  Of course BarnOwl includes a Python utility to create all the suffixed parameters up to any suffix value you declare.

So! Why doesn't BarnOwl default to 999 suffixes? For starters, `BarnOwl.defaults` would increase ten-fold in size to nearly 9MB.  But hey, if you need more than 99 suffixes, feel free to go for it!  That's part of BarnOwl's beauty.

### Testing options
BarnOwl operates in an _endless loop_ to perform a "round of duties" at the start of each minute for all configured Twitter accounts.  But you may want to perform tests on the tweet files you develop or the code you modify.  You can make BarnOwl terminate each time after performing one round of duties by setting this option to "True":
* `StopAfterOneRoundOfDuties = False`

BarnOwl operates in an _endless loop_ but it will check each time after performing a "round of duties" for the existence of a certain file in the same location as `BarnOwl.py`.  A German speaker might want to change "BarnOwl.stop" to "BarnOwl.halt".  Change the filename in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).
* `ProgramStopsIfFileExists = BarnOwl.stop`

NOTE: BarnOwl will write into its log file the fact it found a stop file.

The stop file can contain anything; only its existence matters.  Linux users can issue the shell command `touch BarnOwl.stop` at any time to create it.

## Tweet controls
**ADVICE:** only change these default values if you want to apply them to every account.  (For example, a German speaker might change "friday.txt" to "freitag.txt".)  Otherwise you can _override them_ as needed for any particular account.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

### Random daily tweets
BarnOwl can send a random daily tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  You can decide if your tweets file allows comments via the `...AllowComments` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for details).  You can decide if your tweets allow media such as photos & videos via the `...AllowMedia` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets) for details).
* `RandomDailyTweetsFile = random_daily.txt`
* `RandomDailyTweetsAtThisTime = 0130`
* `RandomDailyTweetsTemplate = {text}`
* `RandomDailyTweetsAllowComments = True`
* `RandomDailyTweetsAllowMedia = True`

_HootSuite cannot yet send a random daily tweet for its customers_

BarnOwl can "thread" multiple daily tweets in a file as a series of replies.  If you set this to "False", then multiple daily tweets in a file will go out each as its own independent status, not as a reply or as a thread.
* `RandomDailyTweetsAreThreaded = True`

_HootSuite cannot yet send tweets as a thread for its customers_

BarnOwl can make daily tweets reply to another tweet by its ID number which you can find at the end of its URL.  This may prove useful if, say, you want all daily tweets to be a reply to some "master" tweet for a series.  **NOTE:** if you set this value AND you choose to thread multiple daily tweets, then the first tweet will be a reply to the ID number and subsequent tweets in the daily file will "thread" from the first tweet in the file.
* `RandomDailyTweetsReplyToID = 0`

**IMPORTANT:** if you set this value to a tweet ID number, then you _must_ begin your first immediate tweet with the Twitter handle (usually your own) that created the tweet.

BarnOwl can _avoid_ certain lines in a random daily tweet file if they contain one or more strings in the tweet.  This may prove useful if, say, you want to make sure your tweets never include a swear word.  Likewise, it can _require_ lines in a random daily tweet file to contain one or more strings in the tweet.  Place each string on a line of its own; you can use multiple lines if you indent each subsequent line with spaces or tabs.
* `RandomDailyTweetsAvoidStrings =`
* `RandomDailyTweetsRequireStrings =`

**Logic:** BarnOwl will not send it a tweet if it contains _any_ of the avoidance string you specify. It will only send a tweet that contains _every_ required string you specify.

### Sequential daily tweets
Sequential daily tweets operate like random daily tweets except that BarnOwl keeps track of the last line it processed so it can tweet the file in order.  The option names all begin with `Sequential...`.
* `SequentialDailyTweetsFile = sequential_daily.txt`
* `SequentialDailyTweetsAtThisTime = 0140`
* `SequentialDailyTweetsTemplate = {text}`
* `SequentialDailyTweetsAllowComments = True`
* `SequentialDailyTweetsAllowMedia = True`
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
* `RandomSundayTweetsAllowMedia = True`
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
* `SequentialSundayTweetsAllowMedia = True`
* `SequentialSundayTweetsAreThreaded = True`
* `SequentialSundayTweetsReplyToID = 0`
* `SequentialSundayTweetsAvoidStrings =`
* `SequentialSundayTweetsRequireStrings =`
* `SequentialSundayTweetsRestartAtEnd = False`

**Hint:** You can set `...TweetsFile` so various days point to the same file, or so multiple accounts point to the same file.  For example, an account might use the same file on both Tuesdays & Saturdays, or multiple accounts might use the same file on Thursdays.

_HootSuite cannot yet send a sequence of day-of-the-week tweets for its customers_

### Immediate tweets
BarnOwl can of course send tweet(s) immediately from a file you specify.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  You can decide if your tweets file allows comments via the `...AllowComments` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for details).  You can decide if your tweets allow media such as photos & videos via the `...AllowMedia` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets) for details).
* `ImmediateTweetsFile = immediate.txt`
* `ImmediateTweetsTemplate = {text}`
* `ImmediateTweetsAllowComments = True`
* `ImmediateTweetsAllowMedia = True`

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

### _Dated_ tweets
BarnOwl can send a dated tweet from a file you specify at a time of your choosing.  You can specify a /path/to/file if you wish or you can let it look for the filename in your Twitter account's base path folder.  This can prove useful if you want to tweet a "10 YEARS AGO TODAY" series, for example.

Place each tweet on a line of its own in the file in the form of either:
* `yyyy-mm-dd Tweet text`
* `mm-dd Tweet text`
* `dd Tweet text`

**Logic:** if you start a date with its year, BarnOwl will send your tweet on that specific date.  If you start a date with its month, it will tweet on that date every year.  If you supply only the date, then it will tweet on that date every month.  Any `yyyy-mm-dd` tweet(s) **supercede** `mm-dd` tweet(s) which **supercede** `dd` tweet(s) if they fall on the same date.

You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  All other options work like their similarly named counterparts:
* `DatedTweetsFile = dated.txt`
* `DatedTweetsAtThisTime = 0150`
* `DatedTweetsTemplate = {text}`
* `DatedTweetsAllowComments = True`
* `DatedTweetsAllowMedia = True`
* `DatedTweetsAreThreaded=True`
* `DatedTweetsReplyToID = 0`
* `DatedTweetsAvoidStrings =`
* `DatedTweetsRequireStrings =`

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
* `UnlikeTweetsFromTheseAccounts = @QuoteCryptogram`