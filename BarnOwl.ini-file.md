The `BarnOwl.ini` file _changes_ default parameters for the overall program and for each Twitter account.  Please store it in the same location as `BarnOwl.py`.  This file allows for [comments and blank lines](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates).

# Program parameters
We begin with default program options.  You can **override** any or all of these default values for **each** Twitter account that BarnOwl processes.
* `[DEFAULT]` <- designates the default section

## Application tokens
Twitter requires that BarnOwl users [obtain a pair of developer application codes](https://apps.twitter.com).  This product is part of a case study, _not_ an app in the traditional sense -- so you'll need to specify your own application codes here:
* `ApplicationToken = value`
* `ApplicationSecret = value`

## Control options
### Suffix range, part 1
BarnOwl provides flexibility for immediate, dated, daily, and day-of-the-week tweets whether random or sequential. But in some cases you might want, say, _multiple_ random Wednesday tweet files or _multiple_ dated tweet files for a specific Twitter account. BarnOwl provides a special parameter to give you this flexibility.  [This parameter has its own page](https://github.com/rsnbrgr/BarnOwl/wiki/Advanced-topic:-iddwrsSuffixRange) to explain why & when you'd want to increase its value:
* `iddwrsSuffixRange = 9`

### Base path for account folders
BarnOwl needs to know the base path where you will store files related to your Twitter account(s).  By default it will look first in the current directory; then it will look in the directory where BarnOwl.py resides; finally it will look for this option.  You can specify the base path here or you can specify a different base path for each account.
* `BasePathForAccountFolders = /path/to/Twitter/accounts`

**ADVICE:** You can _override it_ for an account(s) that resides in a special location, _e.g._ a shared folder for team collaborations.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

Let's say we want BarnOwl to work with @QuoteCryptogram and @rsnbrgr.  We'll create two folders in the base path **without the @ sign**:
* /path/to/Twitter/accounts/QuoteCryptogram
* /path/to/Twitter/accounts/rsnbrgr

You'll see below that it's easy to configure BarnOwl so multiple accounts can share files.  For example, they might all issue a shameless plug on a different day each week using the same tweets file.

### Maximum tweet length
BarnOwl can construct a tweet in various ways.  When it does so, it will make decisions based on a maximum length value.  Twitter _currently_ allows up to 280 characters but you might decide to reduce this value for certain account(s).  This may prove useful if you obtain a text file of inspirational quotes but you only want to tweet the short & pithy ones.  If you tell BarnOwl to randomly build tweets from that file, it will _skip_ any lines that push the tweet over this value.
* `MaxTweetLength = 280`

**ADVICE:** Override the max tweet length only for a specific account that needs a smaller value.  [See below](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) for details on how to do this.

### Testing options
BarnOwl operates in an _endless loop_ to perform a "round of duties" at the start of each minute for all configured Twitter accounts.  But what if you wish to perform tests on the tweet files you develop?  You can make BarnOwl terminate after performing one round of duties by setting this option to True:
* `StopAfterOneRoundOfDuties = False`

BarnOwl operates in an _endless loop_ but it will check each time after performing a "round of duties" for the existence of a certain file in the same location as `BarnOwl.py`.  A German speaker might want to change "BarnOwl.stop" to "BarnOwl.halt".  Change the filename in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).
* `ProgramStopsIfFileExists = BarnOwl.stop`

NOTE: BarnOwl will write into its log file the fact it found a stop file.

The stop file can contain anything; only its existence matters.  Linux users can issue the shell command `touch BarnOwl.stop` at any time to create it.

# Account parameters
Most program defaults exist so they can be modified at the account level.  BarnOwl knows which account(s) to work with because they appear in brackets after the `[DEFAULT]` section:
* `[@TwitterAccount]` <- designates a Twitter account section

BarnOwl processes accounts in the order they appear.  BarnOwl has **no limit** on the number of accounts it will process.

_HootSuite limits the number of accounts based on what a customer will pay_

BarnOwl requires two authorization "tokens" for each Twitter account it will process.  If BarnOwl will process multiple accounts, then you _must_ specify these tokens in each account's section (see below).
* `OAuthToken = value`
* `OAuthSecret = value`

You can specify a **unique** [base path for the account folder](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#base-path-for-account-folders) and/or a **unique** [maximum tweet length](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#maximum-tweet-length) here if needed:
* `BasePathForAccountFolders = /path/to/Twitter/accounts`
* `MaxTweetLength = 280`

**ADVICE:** Only change values at the `[DEFAULT]` level if you want to apply them to _every_ account.  For example, a German speaker might change "friday.txt" to "freitag.txt".  Otherwise, you can _override them_ as needed for a particular account.  See below for details on how to do this.

# Tweet parameters
Tweet parameters appear under a `[@TwitterAccount]` section.  You only need to specify the parameters you wish to **change**.

## Suffix range, part 2
By default you can specify a [suffix](https://github.com/rsnbrgr/BarnOwl/wiki/Advanced-topic:-iddwrsSuffixRange) from 1 to 9 for every tweet parameter, giving you the power to configure up to 10 _different_ immediate, dated, daily, and day-of-the-week tweet files.  This example shows the defaults you can change for immediate tweets suffix #7:
* `ImmediateTweetsFile7 = immediate7.txt` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsfile-parameter)
* `ImmediateTweetsTemplate7 = {text}` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetstemplate-parameter)
* `ImmediateTweetsAllowComments7 = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowcomments-parameter)
* `ImmediateTweetsAllowRetweetID7 = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowretweetid-parameter)
* `ImmediateTweetsAllowMedia7 = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowmedia-parameter)
* `ImmediateTweetsAreThreaded7 = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsarethreaded-parameter)
* `ImmediateTweetsReplyToID7 = 0` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsreplytoid-parameter)
* `ImmediateTweetsAvoidStrings7 =` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsavoidstrings-parameter)
* `ImmediateTweetsRequireStrings7 =` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsrequirestrings-parameter)

Having options for different immediate, dated, daily, and day-of-the-week tweets means you can:
* use different _templates_ for tweets
* attach tweets to different _threads_
* set tweets to reply to a _specific_ tweet ID
* ensure tweets _avoid_ various words or phrases
* ensure tweets _contain_ various words or phrases

This **real-world example** shows how @rsnbrgr configures immediate tweets to build up threads on various topics:
* `[@rsnbrgr]`
* `# BarnOwl Case Study immediate tweets use file immediate.BarnOwl`
* `ImmediateTweetsFile1 = immediate.BarnOwl`
* `ImmediateTweetsReplyToID1 = 1073856238117707776`

You can of increase the default suffix range if you need more flexibility.  See [this page](https://github.com/rsnbrgr/BarnOwl/wiki/Advanced-topic:-iddwrsSuffixRange) for specific details.


## Immediate tweets
BarnOwl can of course send tweet(s) immediately from a file you specify.  Place each tweet on a line of its own in the file.  You can control any given immediate tweets file by tweaking its associated parameters:
* `ImmediateTweetsFile = immediate.txt` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsfile-parameter)
* `ImmediateTweetsTemplate = {text}` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetstemplate-parameter)
* `ImmediateTweetsAllowComments = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowcomments-parameter)
* `ImmediateTweetsAllowRetweetID = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowretweetid-parameter)
* `ImmediateTweetsAllowMedia = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowmedia-parameter)
* `ImmediateTweetsAreThreaded = True` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsarethreaded-parameter)
* `ImmediateTweetsReplyToID = 0` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsreplytoid-parameter)
* `ImmediateTweetsAvoidStrings =` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsavoidstrings-parameter)
* `ImmediateTweetsRequireStrings =` [<- details](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsrequirestrings-parameter)

Remember that you can append a [suffix](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#suffix-range) to each parameter, giving you granular control for 100 different immediate tweets files.  For example:
* `ImmediateTweetsFile7 = AnyFilenameYouChoose.txt`

You can decide if your tweets allow media such as photos & videos via the `...AllowMedia` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets) for details).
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

**Logic:** BarnOwl will ignore a tweet line if it contains _any_ of the avoidance strings you specify. It will only send a tweet that contains _every_ required string you specify.

## Tweet parameters
Please note that each tweet parameter can have a **suffix** that ranges from 1 to 99.  This means _each Twitter account_ BarnOwl processes can handle up to 1,800 different tweet filenames, each with their own associated parameters:
* 100 different immediate tweet files
* 100 different dated tweet files
* 100 different random daily tweet files
* 100 different sequential daily tweet files
* 700 different random Sunday-Saturday tweet files
* 700 different sequential Sunday-Saturday tweet files

See the "Suffix range" information in [the `BarnOwl.defaults` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.defaults-file#suffix-range) for more details.

### `...TweetsFile` parameter
* `ImmediateTweetsFile = immediate.txt`

The file you specify here may contain blank lines.  It also may contain [comments](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) _if_ (repeat _"if"_) the [...TweetsAllowComments](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#tweetsallowcomments-parameter) parameter allows it.  [Click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for more details.

### `...TweetsTemplate` parameter
* `ImmediateTweetsTemplate = {text}`

This parameter adds headers & footers to your tweets.  Let's say you specify `Dear Computer Users,\n\n{text}\n\nLove,\nRob` as your template.  BarnOwl will construct a tweet that looks like [this actual tweet](https://twitter.com/vmyths/status/860446727249305600).  Notice how `\n` starts a new line. [Click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for more details.

### `...TweetsAllowComments` parameter
* `ImmediateTweetsAllowComments = True`

[Click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for more details.

### `...TweetsAllowRetweetID` parameter
* `ImmediateTweetsAllowRetweetID = True`

[Click here](https://github.com/rsnbrgr/BarnOwl/wiki/RTs-&-QTs:-Retweets-and-Quote-tweets#what-if-you-need-to-tweet-just-an-integer) for more details.

### `...TweetsAllowMedia` parameter
* `ImmediateTweetsAllowMedia = True`

### `...TweetsAreThreaded` parameter
* `ImmediateTweetsAreThreaded = True`

### `...TweetsReplyToID` parameter
* `ImmediateTweetsReplyToID = 0`

### `...TweetsAvoidStrings` parameter
* `ImmediateTweetsAvoidStrings =`

This parameter helps you avoid tweeting a horrible swear word; mentioning your competitors by name; tooting your own account in an "#ff" tweet file...

NOTES: BarnOwl will avoid a tweet line if it contains ANY of the forbidden words or phrases you specify.  It is case-insensitive meaning "Value" is the same as "value" is the same as "VALUE".

### `...TweetsRequireStrings` parameter
* `ImmediateTweetsRequireStrings =`

This parameter ensures BarnOwl will only tweet a line if it contains word(s) or phrase(s) you specify.  Let's say you want to do a series of sequential Sunday tweets where you recite every verse from the Bible that mentions "Boaz."  If you already have a file with every Bible verse, then you can do the following:
* `SequentialSundayTweetsFile = EveryBibleVerse.txt`
* `SequentialSundayTweetsTemplate = {text}`
* `SequentialSundayTweetsRequireStrings = boaz`

NOTES: BarnOwl will process a tweet line if it contains ANY of the required words or phrases you specify.  It is case-insensitive meaning "Value" is the same as "value" is the same as "VALUE".


### Random daily tweets
BarnOwl can send a random daily tweet from a file you specify at a time of your choosing.  Place each tweet on a line of its own in the file.  You can add headers & footers to your tweets via the `...Template` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates#templates) for details).  You can decide if your tweets file allows comments via the `...AllowComments` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates) for details).  You can decide if your tweets allow media such as photos & videos via the `...AllowMedia` option ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/Media-files-in-tweets) for details).
* `RandomDailyTweetsFile = random_daily.txt`
* `RandomDailyTweetsAtThisTime = 0134`
* `RandomDailyTweetsTemplate = {text}`
* `RandomDailyTweetsOnTheseDays = Monday Tuesday Wednesday Thursday Friday Saturday Sunday`
* `RandomDailyTweetsAllowComments = True`
* `RandomDailyTweetsAllowRetweetID = True`
* `RandomDailyTweetsAllowMedia = True`
* `RandomDailyTweetsAreThreaded = True`
* `RandomDailyTweetsReplyToID = 0`
* `RandomDailyTweetsAvoidStrings =` 
* `RandomDailyTweetsRequireStrings =` 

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