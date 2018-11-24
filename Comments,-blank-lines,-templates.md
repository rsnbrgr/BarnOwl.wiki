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