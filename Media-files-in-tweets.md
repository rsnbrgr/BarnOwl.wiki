BarnOwl can process media files in tweets.  You can use the [template.media file](https://github.com/rsnbrgr/BarnOwl/blob/master/template.media) as a starting point, and you can look at [this file](https://github.com/rsnbrgr/BarnOwl/blob/master/Tallil_2003.txt) to see how it's used in a real-world situation.

Media file(s) come **before** tweet text. Use double brackets to encapsulate a media file, _e.g._:

* `[[path/to/file]] Tweet text here`
* `[[path/to/file1]] [[path/to/file2]] Tweet text here`

Twitter currently accepts up to _four_ photos **or** _one_ animated .gif **or** _one_ video.  BarnOwl ignores any white space between the double brackets.  The text of a tweet begins after any white space after the last media file you specify.

IMPORTANT: if you submit multiple tweets as a thread AND you set the .INI file's "...TweetsReplyToID" option to a Twitter status ID number to create a thread, then your first tweet MUST start with the Twitter handle (usually your own) that created the tweet you will initially reply to.

# Absolute / relative paths
You can specify media files with absolute or relative paths -- but please note that relative paths start from the `BasePathForAccountFolders` for the specific account that will send the tweet.  Consider using absolute paths if multiple accounts will upload the same media file.  (Advanced users can of course use hard links.)

## Example
The @rsnbrgr account uses relative paths in [this file that uploads photos](https://github.com/rsnbrgr/BarnOwl/blob/master/Tallil_2003.txt).  The BarnOwl.ini file sets `BasePathForAccountFolders = /home/rob/Twitter/accounts` for @rsnbrgr, which means relative paths start from **/home/rob/Twitter/accounts/rsnbrgr**.