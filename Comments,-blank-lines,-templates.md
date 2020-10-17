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
* `RandomDailyTweetsTemplate = Can you solve today's famous quote #cryptogram? No letter represents itself:\n\n{text}`

_HootSuite cannot yet provide a templates option to its customers_


## Security decision for templates
[Python PEP 3101](https://www.python.org/dev/peps/pep-3101/#id29) discusses the "security considerations" for the type of string formatting used for BarnOwl's `...Template` options.  The author has considered this.

BarnOwl **trusts** the template formatting commands you specify in [the .ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file).  This gives you the _power_ to decide where to insert a tweet within the template -- _plus_ you can take full advantage of other features in Python's `string.format()` method if (repeat: "if") you know the language.  But you must restart the program if you change a template; BarnOwl provides no mechanism to change templates on-the-fly.

BarnOwl **disregards** formatting commands (and every other type of command) in the text of a tweet.  This gives you the _security_ to write or append to tweet files on-the-fly; you don't need to restart the program.  For example, you might [scrape the Dow Jones index each day at the closing bell](https://stackoverflow.com/questions/26790955/scraping-yahoo-finance-for-dow-index-in-python) and write it to an [immediate.txt file](https://github.com/rsnbrgr/BarnOwl/blob/master/template.280) located on a shared drive.  If by some chance a dangerous über-hacker coworker injects a cyber pathogen into your text, it will go out as ... well, _plain ol' text_.

BarnOwl's `...AvoidStrings` options in [the .ini file](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) give you further control over incoming text.  For example, you might add typical swear words to the list of strings that should never appear in a tweet.  If by some chance a disgruntled employee adds naughty text to a tweet file, BarnOwl won't send it.