BarnOwl can process media files in tweets.  You can use the [template.media file](https://github.com/rsnbrgr/BarnOwl/blob/master/template.media) as a starting point.

Media file(s) come **before** tweet text. Use double brackets to encapsulate a media file, _e.g._:

* `[[path/to/file]] Tweet text here`
* `[[path/to/file1]] [[path/to/file2]] Tweet text here`

Twitter currently accepts up to _four_ photos **or** _one_ animated .gif **or** _one_ video.  BarnOwl ignores any white space between the double brackets.  The text of a tweet begins after any white space after the last media file you specify.

Note that relative file paths start from the `BasePathForAccountFolders` for the specific account that will send the tweet.  Advanced users might prefer 

IMPORTANT: if you use this template for multiple tweets AND you set the .INI file's "...TweetsReplyToID" option to a Twitter status ID number to create a thread, then your first tweet MUST start with the Twitter handle (usually your own) that created the tweet you will initially reply to.