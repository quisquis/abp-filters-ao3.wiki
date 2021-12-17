Put the keywords you want to block in a statement like this, separating with pipes (|):

`archiveofourown.org#?#li.group:-abp-has(li:-abp-contains(/Keyword|Character/Character|Another Keyword/))`

If your ad blocker has somewhere you can copy-paste filters (like a “My filters” section, etc.) just stick your statements there.

Your ad blocker will block any story with tags that contains those words.

## Block by exact tag

The statement above blocks any tags that contain your keyword.  For example, if you use it to block ‘Angst’,  it will also block tags like ‘No  Angst’. This may or may not be what you’re going for, depending on the  tag.

To block exact tags, put them in a statement like this:

`archiveofourown.org#?#li.group:-abp-has(a[href*="/Angst/" i], a[href*="/Hurt*s*No%20Comfort/" i])`

* This statement blocks the ‘Angst’ tag. (Or ‘angst’ - the ‘i’ option makes it case insensitive.) It doesn’t block ‘No Angst‘.
* We’re also blocking ‘Hurt/No Comfort’ to show how special characters look with this method. You have to replace spaces with %20, forward slashes with \*s\*, question marks with \*q\*, periods with \*d\*, and hashtags with \*h\*.
* If you’re on desktop you can Right Click - Inspect the tag, and just copy how it looks there.

## Importing as a custom filter list

If your ad blocker doesn’t have a place to copy-paste your statements, check if it has a place where you can  import custom filters. With this method, you’ll have to make your own filter list and  upload it somewhere like Google Drive or GitHub. Check out the example [here](https://github.com/quisquis/abp-filters-ao3/blob/main/block-by-rating.txt) that blocks works with a mature or explicit rating, and a couple of links [here](https://github.com/quisquis/abp-filters-ao3/wiki/Further-reading) that walk you through how to make your own.

## Other blocking options

**Block by rating**

`archiveofourown.org#?#li.group:-abp-has(span.rating-mature, span.rating-explicit)`

**Block by author**

`archiveofourown.org#?#li.group:-abp-has(a[rel~="author"][href*="/BlockThisAuthor/"])`

**Block comments by specific users**

`archiveofourown.org#?#li.comment:-abp-has(a[href*="/BlockThisCommenter/"])`

**Block comments with specific keywords**

`archiveofourown.org#?#li.comment:-abp-has(blockquote:-abp-contains(/Block This Phrase/))`

## Pros and Cons

Pros:

* Works on desktop and mobile (as long as your ad blocker does)
* If you already have an ad blocker, you don’t have to download any other apps

Cons:

* Not as fancy as actual extensions like AO3 Savior and AO3rdr. (I’m pretty sure they let you do stuff like toggle works between blocked and unblocked, and tell you which tags are blocking specific stories.)
