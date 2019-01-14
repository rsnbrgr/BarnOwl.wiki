Twitter is a finicky beast -- and we can describe BarnOwl as a finicky beast, too, in that you work with it via text files.  Things can happen.  Let's troubleshoot your problem!

# Length issues
If you create tweet files in some automated fashion, e.g. you parsed a list of memorable quotes, some of them may be too long for Twitter to accept.  BarnOwl watches the .ini file's `MaxTweetLength` value ([click here](https://github.com/rsnbrgr/BarnOwl/wiki/BarnOwl.ini-file#maximum-tweet-length) for details) and it ,will **ignore** tweets that exceed the length you specify.
* Is your tweet longer than Twitter's allowed limit (currently 280 characters)?
* Is your tweet longer than the `MaxTweetLength` value in BarnOwl.ini file?