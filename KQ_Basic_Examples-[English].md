# Basic Examples for the Krile Query
**Note:** These codes could eventually break your client (few reported issues), so just reset your client with deleting the files from the `AppData/Local/Krile`-folder

## How to create/modify a Query
First, right click on the white space under the textbox and select the first option, which should look like this:

![Column_RightClick_Example](http://puu.sh/9oYCr.png)

After that, you can see the following Window:

![KrileQuery_Window](http://puu.sh/9oYHD.png)

There are only two elements in this Window, we want to focus on, for now:
* The top-most field is for the name of the column, _choose something that explains it easily!_
* The textbox in the center of the screen where you can enter your Query.

## Codes to load/modify different timelines

### Direct Messages
With this query, you can load your direct messages

`FROM messages WHERE ()`

### Modifying other Timelines
Krile currently loads incoming direct messages into your Home and Mentions-column, to stop those from appearing, simply add...

`& !direct_message` to the end of the Mentions-query, and

`| !direct_message` to the end of the Home-query.

### Loading Lists
To load a specific list from you or another user, simply write a query containing this code:

`FROM list:"username/listname" WHERE ()`

Just replace `username` with the @username of the list-owner and `listname` with the name of the list you want to get.

**Notice:** If the listname contains spaces, replace them with `-` or you might get an error.

**Example:** `pixeldesu/this is a list` **won't** work, but `pixeldesu/this-is-a-list` works!