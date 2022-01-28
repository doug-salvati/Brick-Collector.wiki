Press `⌘,` to open Brick Collector preferences.

## Rebrickable API Key
Brick Collector uses the Rebrickable API to retrieve data on behalf of the user via their API Key. You can obtain an API Key at https://rebrickable.com/api/ and paste it into the text field. Without a valid key, attempts to search for parts and sets to add to your collection will not work.

## Color Names
Controls what names are used in the app to refer to brick colors. It swaps names only and has no impact on your collection.
- **Official**: Color names used by the LEGO® Group.
- **BrickLink** (Default): Color names used by bricklink.com.
- **Rebrickable**: Color names used by Rebrickable. These are the colors used internally by the app.

### Update Part Colors
LEGO occasionally introduces new colors. Brick Collector polls for new color data on a weekly basis, but this button can be used to do it sooner. If you have a new set, running this will make sure parts are displayed with the right color names and samples.

## Default Part Addition
Determines which search option is selected by default when the Add Part menu is opened. Learn more about search options [here](https://github.com/doug-salvati/Brick-Collector/wiki/Parts/#part-addition). Searching **by Element ID* is the default choice.

## Display Set Suffixes
Sets are identified on Rebrickable and elsewhere with their set number from the box, as well as a suffix (usually '-1') to accommodate for alternate or updated product versions, or sets from a collection.
- **Always**: Always show the suffix no matter what it is.
- **Never**: Never display the suffix.
- **When not 1** (default): A majority of sets have a suffix of '-1', so only show the suffix if it is not '-1'.