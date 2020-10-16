The `BarnOwl.defaults` file initializes **all** program-level parameters.  Please store it in the same location as `BarnOwl.py`.  This file allows for [comments and blank lines](https://github.com/rsnbrgr/BarnOwl/wiki/Comments,-blank-lines,-templates).

This file is LONG: it contains nearly **30,000 lines** of parameters with their settings.  Why?  Because unlike HootSuite, you can change ALL of BarnOwl's default behaviors if you wish!

Some of these parameters originally appeared in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).  However, the introduction of the `iddwrsSuffixRange` option (see below) created far too many new parameters; everything _had_ to move into a default file.  As a bonus, it streamlined `BarnOwl.ini` and the two files now complement each other:
* `BarnOwl.defaults` _specifies_ default parameters
* `BarnOwl.ini` _overrides_ default parameters

# Program defaults
All of these parameters set default options in the `[DEFAULT]` section of the configuration file.  Use [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides) to **override** any or all of these default values for **each** Twitter account BarnOwl will process.

## Tokens
Twitter requires two _application_ tokens to identify the BarnOwl application plus two _account_ tokens for each Twitter account you wish to process.  `BarnOwl.defaults` creates all four parameters with blank values in the `[DEFAULT]` section.  You should **override** these defaults in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#account-defaults--overrides).

### Application tokens
Twitter requires that BarnOwl users [obtain a pair of developer application codes](https://apps.twitter.com).  This product is part of a case study, _not_ an app in the traditional sense -- so you'll need to specify your own application codes.  Override these default values in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file):
* `ApplicationToken = value`
* `ApplicationSecret = value`

### Account tokens
BarnOwl requires two authorization "tokens" for each account it works with.  If BarnOwl will operate with multiple accounts, then you _must_ specify the tokens within each account's options (see below).  _Override_ these parameters in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) for each account you create, even if it's for just one account:
* `OAuthToken = value`
* `OAuthSecret = value`

## Control options
### Base path for account folders
BarnOwl must know the base path where you will store files related to your Twitter account(s).  By default it will look first in the current directory; then it will look in the directory where BarnOwl.py resides; finally it will look for this option.  You can specify the base path here or you can specify a different base path for each account.
* `BasePathForAccountFolders = /path/to/Twitter/accounts`

**ADVICE:** _Override_ this parameter in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) even if it's just for one account.

### Maximum tweet length
BarnOwl can construct a tweet in various ways.  When it does so, it will make decisions based on a maximum length value.  Twitter _currently_ allows up to 280 characters but you might decide to reduce this value for certain account(s).  This may prove useful if you obtain a text file of inspirational quotes but you only want to tweet the short & pithy ones.  If you tell BarnOwl to randomly build tweets from that file, it will skip any lines that push the tweet over this value.
* `MaxTweetLength = 280`

**ADVICE:** You can _override it_ for specific account(s) or tweet files that need a smaller value.  See [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) for details.

### Testing control
BarnOwl operates in an _endless loop_ to perform a "round of duties" at the start of each minute for all configured Twitter accounts.  But what if you wish to perform tests on the tweet files you develop?  You can make BarnOwl terminate after performing one round of duties by setting this option to True:
* `StopAfterOneRoundOfDuties = False`

BarnOwl operates in an _endless loop_ but it will check each time after performing a "round of duties" for the existence of a certain file in the same location as `BarnOwl.py`.  A German speaker might want to change "BarnOwl.stop" to "BarnOwl.halt".  Change the filename in [the BarnOwl.ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).
* `ProgramStopsIfFileExists = BarnOwl.stop`

NOTE: BarnOwl will write into its log file the fact it found a stop file.

The stop file can contain anything; only its existence matters.  Linux users can issue the shell command `touch BarnOwl.stop` at any time to create it.

## Suffix range
BarnOwl provides flexibility for immediate, dated, daily, and day-of-the-week tweets whether random or sequential.  But in some cases you might want, say, _multiple_ random Wednesday tweet files or _multiple_ dated tweet files for a specific Twitter account.  BarnOwl provides a special parameter to give you this flexibility:
* `iddwrsSuffixRange = 99`

_TRIVIA: "iddwrs" stands for Immediate, Dated, Daily, Weekday, Random, Sequential_

In essence, this suffix range gives you a specific type of tweet file _plus 99 suffixed_ files for a total of 100.  Every one of the immediate, dated, daily, and day-of-the-week tweet parameters can be suffixed to provide full granular control over any tweet series you wish to create.  This means _each Twitter account_ BarnOwl processes can handle up to 1,800 different tweet filenames, each with their own associated parameters:
* 100 different immediate tweet files
* 100 different dated tweet files
* 100 different random daily tweet files
* 100 different sequential daily tweet files
* 700 different random Sunday-Saturday tweet files
* 700 different sequential Sunday-Saturday tweet files

Unlike HootSuite, BarnOwl lets you create various "tweet series" for each of your products, each of your high-profile employees, each of your hobbies, each of your kids -- for each account BarnOwl processes!  And yes, we'll discuss it below in more detail.

If you wish to _reduce_ this value -- say, to support an old reliable workhorse with limited RAM -- then feel free to specify it under the `[DEFAULT]` section in `BarnOwl.ini`.  But if you wish to _increase_ this value, you should change it in `BarnOwl.defaults` and supply all the appropriate suffixed parameters to this file.  BarnOwl includes a Python utility to create all the suffixed parameters up to any suffix value you declare.

So! Why doesn't BarnOwl default to 999 suffixes? For starters, `BarnOwl.defaults` would increase ten-fold in size to nearly 9MB.  But hey, if you need more than 99 suffixes, feel free to go for it!  That's part of BarnOwl's beauty.

### Suffix decision: a programming discussion
BarnOwl **specifically** uses a suffix range of 1-99 like so:
* `iddwrsSuffixRange = 99`
* `ImmediateTweetsFile = immediate.txt`
* `ImmediateTweetsFile1 = immediate1.txt`
* `ImmediateTweetsFile1 = immediate2.txt`
* ...
* `ImmediateTweetsFile99 = immediate99.txt`

This creates a bit of _extra(neous)_ programming in BarnOwl.  First: it immediately adds 1 to the value at readin.  This lets us create a simple data structure that we can index from 0 to 99.  Second: BarnOwl includes a simple global function that replaces index str(0) with a blank string.

C & Python programmers may ask "why didn't you specify `ImmediateTweetsFile0` for simplicity's sake?"

And it's a valid question: why did I go to so much effort in a program that only Python programmers will ever use?

I answer by saying "I didn't write this program for me."  I actually wrote it to **show HootSuite how to better support their customers on Twitter!**  Their customers won't normally count from 0 -- and I went back to my days as a COBOL analyst where I _had_ to make decisions for the user at the expense of the programmer.

"You made your own life harder just to show HootSuite how to better support PR wonks on Twitter who count in positive integers?"  Exactly!  The BarnOwl Case Study exists to teach HootSuite's [programmateurs](https://twitter.com/rsnbrgr/status/1082864449604800514) how to do their job.

## Tweet controls
### Immediate, dated, daily, and day-of-the-week tweets
Only change these default values if you want to apply them to every account.  For example, a German speaker might change "friday.txt" to "freitag.txt".  Otherwise you should _override them_ as needed for any particular account.  Each tweet parameter is explained in detail (and why you'd want to override it) in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).

### Unlike tweets
BarnOwl can "un-like" your tweets after a given number of days.  This may prove useful if you don't want people to see what you **used** to like a long time ago.  Each unlike-tweets parameter is explained in detail (and why you'd want to override it) in [the `BarnOwl.ini` file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).