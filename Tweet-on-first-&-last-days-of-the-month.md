Let's state the obvious: HootSuite users can schedule a tweet for the _first_ day of a month. And they can schedule a tweet for the _last_ day of a month.

Except HootSuite forces its customers to schedule each first or last day of the month individually.  BarnOwl makes it far easier to do so.

## First day of the month
In any dated tweets file you can send a tweet every first day of each month as follows:
* `01 This tweet goes out the first day of every month`

In any dated tweets file you can send a **random** tweet every first day of each month as follows:
* `01 This tweet goes out the first day of every month`
* `01 On the first day of every month this tweet will go out`
* `01 Every month on the first day this tweet goes out`

In the scenario above, BarnOwl chooses one at random on the first day of each month.

Ah, but what if you want every month _except February_ to send a default tweet?  It will look something like this:
* `01 This tweet goes out on the first day of every month except February`
* `02-01 This tweet goes out the first day each February`

In the scenario above, the "02-01" tweet takes precedence over the "01" tweet.

## Last day of the month
BarnOwl makes it easier than HootSuite to send a tweet on the last day of any given month in any given dated tweets file:
* `31 This tweet goes out the last day each January, March, May, July, August, October, and December`
* `02-28 This tweet goes out the last day of February not in a leap year`
* `02-29 This tweet goes out the last day of February in a leap year`
* `2024-02-28` <- this _blank_ tweet takes precedence over a 02-28 tweet
* `2028-02-28` <- this _blank_ tweet takes precedence over a 02-28 tweet
* `04-30 This tweet goes out the last day each April`
* `06-30 This tweet goes out the last day each June`
* `09-30 This tweet goes out the last day each September`
* `11-30 This tweet goes out the last day each November`

In just **nine** lines of text, we told BarnOwl to send a tweet the last day of each month for the rest of the **decade**!