# BarnOwl: better support for Twitter than HootSuite
BarnOwl began as a [Twitter rant](https://twitter.com/rsnbrgr/status/1044359119610634241) after the author purchased a $760 Linux laptop just to teach "a thing or two" to the programmers behind the for-profit "HootSuite" application.  The author is an old mainframe analyst who believes HootSuite "make[s its] customers type & mouseclick to the point of tedium so their bosses can see them 'working' all the time."  This project will "tackle the tedium," "add functionality," and "remove arbitrary limitations" found in HootSuite.

Ultimately, BarnOwl exists to encourage HootSuite to incorporate its ideologies into their product line.  The author himself uses it to support various Twitter accounts under his control:
* **[BibleCryptogram](https://twitter.com/BibleCryptogram):** daily cryptogram puzzles for the faithful who prefer the King James Version of the Holy Bible
* **[ObamaCryptogram](https://twitter.com/ObamaCryptogram):** daily cryptogram puzzles of tweets from the 44th President of the United States
* **[QuoteCryptogram](https://twitter.com/QuoteCryptogram):** daily cryptogram puzzles of famous quotes throughout history, no F-bombs
* **[SolveCryptogram](https://twitter.com/SolveCryptogram):** a bot that helps you solve cryptogram puzzles ([documented here](https://github.com/rsnbrgr/SolveCryptogram/wiki/SolveCryptogram))
* **[rsnbrgr](https://twitter.com/rsnbrgr):** the author's _personal_ Twitter account
* **[vmyths](https://twitter.com/vmyths):** the author's _professional_ Twitter account

## Fundamental difference between the two
HootSuite falls into the "software as a service" category: it exists online using a web-based or app-based user interface.  They do all the administrative work in the cloud and you play only the role of a user.

BarnOwl, on the other hand, operates from a server under your control.  You play the roles of both its administrator and user.

## What separates BarnOwl from HootSuite
Again, BarnOwl exists to show the HootSuite team how to provide more specific and more robust support for Twitter.

### No arbitrary limits
HootSuite limits the number of _personas_ based on your subscription level.  This translates to a finite limit of Twitter _personas_.  BarnOwl has no such limits.

Paying subscribers can upload at most 350 tweets at a time to HootSuite.  BarnOwl has no such limits to the number of tweets you supply it at one time.

HootSuite requires a specific date/time for a tweet if it won't publish immediately.  BarnOwl offers robust options for any number of accounts to issue any number of tweets scheduled by:
* specific year/month/date, at a specific hour/min or at a default time
* daily at given time(s), tweeted in order or picked at random
* day(s) of the week at given time(s), tweeted in order or picked at random
* day(s) of the month at given time(s), tweeted in order or picked at random
* date(s) of the year at given time(s), tweeted in order or picked at random

This means any given Twitter _persona_ can issue two tweets daily; and a tweet every Monday; and a tweet every 15th of the month; and a tweet every October 4th; and a tweet on 25 September 2021.

### Robust defaults
HootSuite assumes many defaults.  BarnOwl lets you [tailor the defaults for each account](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file) if you wish, with granular defaults for each _type_ of tweet.  This means you can send out daily tweets at 1:29am & 2:11pm; tweets on Mondays at 4:17pm; tweets every 15th of the month at 3:23am; tweets every October 4th at 6:09pm; and a tweet on 25 Sep 2021 at 8:30am.

### Prepend & append text
HootSuite doesn't let you arbitrarily specify or change standard portions of text across multiple tweets.  BarnOwl lets you specify templates for your tweets -- with different templates for each day of the week, for tweets sent randomly, for tweets sent sequentially, and so on.  For example, if you set up a random Friday series of tweets, this means you could:
* create a tweets file with just one Twitter handle per line
* specify a template "Our #ff this week is {0} ... BarnOwl makes it happen!"

and a randomly generated tweet on Fridays might read "Our #ff this week is @SwiftOnSecurity ... BarnOwl makes it happen!"

Prepend & append is _granular_.  You can specify different text for each account, and for your daily tweets, and for your day-of-the-week tweets, and for tweets sent out immediately, and for tweets sent out in random order, and for tweets sent out in sequential order, and for...

### Give your "likes" a _lifespan_
HootSuite doesn't "unlike" tweets after a given time.  BarnOwl can place a lifespan on your likes if you so choose.  It will check each Twitter _persona_ daily (at a time you can specify) and undo any likes older than NNN days.  Each _persona_ can specify a different lifespan or leave them alone.