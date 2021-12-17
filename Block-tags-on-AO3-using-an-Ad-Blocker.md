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