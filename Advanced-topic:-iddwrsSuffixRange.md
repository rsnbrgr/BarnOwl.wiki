BarnOwl provides flexibility for immediate, dated, daily, and day-of-the-week tweets whether random or sequential.  But in some cases you might want, say, _multiple_ random Wednesday tweet files or _multiple_ dated tweet files for a specific Twitter account.  BarnOwl provides a special parameter to give you this flexibility:
* `[DEFAULT]`
* `iddwrsSuffixRange = 9`

_TRIVIA: "iddwrs" stands for Immediate, Dated, Daily, Weekday, Random, Sequential_

In essence, this suffix range gives you any specific type of tweet file _plus 9 suffixed_ files for a default total of 10.  Every one of the immediate, dated, daily, and day-of-the-week tweet parameters can be suffixed to provide granular control over any tweet series you wish to create.  This means _each Twitter account_ BarnOwl processes can handle up to 180 different tweet filenames, each with their own associated parameters:
* 10 different immediate tweet files
* 10 different dated tweet files
* 10 different random daily tweet files
* 10 different sequential daily tweet files
* 70 different random Sunday-Saturday tweet files
* 70 different sequential Sunday-Saturday tweet files

Unlike HootSuite, BarnOwl lets you create various "tweet series" for each of your products, each of your high-profile employees, each of your hobbies, each of your kids -- for each account BarnOwl processes!  And yes, we'll discuss it below in more detail.

You can **increase** the `iddwrsSuffixRange` value anytime you need more flexibility.  That's part of BarnOwl's beauty!  Author @rsnbrgr did exactly this, setting it to 99 so he can work with [dozens of dated tweet files](https://twitter.com/search?q=this%20date%20in%20hysteria%20from%3Avmyths&src=typed_query&f=live).

### Suffix: a programming decision
BarnOwl **specifically** uses a suffix range of 1-9 like so:
* `iddwrsSuffixRange = 9`
* `ImmediateTweetsFile = immediate.txt`
* `ImmediateTweetsFile1 = immediate1.txt`
* `ImmediateTweetsFile2 = immediate2.txt`
* ...
* `ImmediateTweetsFile9 = immediate9.txt`

This creates a bit of _extra(neous)_ programming.  First: BarnOwl immediately adds 1 to the value at readin.  This lets us create a simple data structure that we can index from 0 to 99.  Second: BarnOwl includes a simple global function that replaces index `str(0)` with a blank string.

C & Python programmers may ask "why didn't you specify `ImmediateTweetsFile0` for simplicity's sake?"  And it's a valid question: why go to so much effort in a program that only Python programmers will ever use?

I answer by saying "I didn't write this program for me."  I wrote it to **show HootSuite how to better support their customers on Twitter!**  Their customers won't normally count from 0 -- and I went back to my days as a COBOL analyst where I _had_ to make decisions for the user at the expense of the programmer.

"You made your own life harder just to show HootSuite how to better support PR wonks on Twitter who count in positive integers?"  Exactly!  The BarnOwl Case Study exists to teach HootSuite's [programmateurs](https://twitter.com/rsnbrgr/status/1082864449604800514) how to do their job.