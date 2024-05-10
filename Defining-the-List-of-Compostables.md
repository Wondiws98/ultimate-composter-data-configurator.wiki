Defining an item as compostable is really easy, it all starts with the "entries" field, like so:

`{
	"entries": [
	]
}`

Then we can start to add "entry" objects. "Entry" objects can accept the following fields:

**"item"**: Expects a string, used to define a singular item, as to be a valid item identifier.

**"items"**: Expects an array of strings, used to define compostable items in bulk, each strings as the a valid item identifier
"
