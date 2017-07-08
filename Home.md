# The Robot Design Game Wiki

This wiki contains the extra materials that appears on the
webpage for each card in the [Robot Design Game](http://robot-design.org/).


**Concept:** Each card has a QR code in the back.
For example, consider the card:

<img src="http://robot-design.org/decks/3/cards/gelsight-front_frame.jpg" width="180"/>
<a href="http://robot-design.org/decks/3/cards/gelsight-back_frame.jpg"><img src="http://robot-design.org/decks/3/cards/gelsight-back_frame.jpg" width="180"/></a>

The QR code links to [a page containing extra information about the card][gelsight].

The extra information can be all kinds of educational materials, such as:

- videos
- datasheets
- link to papers and bibliography references

That extra information is contained in this wiki, so that it can be edited collaboratively.

For the card above, the extra information is [in this wiki page](gelsight).

[gelsight]: http://robot-design.org/decks/3/cards/gelsight.html

## How to edit the extra information

This is how it works:

1. First, log in into your Github account.
2. Find the card that you want to edit in the list below.
3. Read the formatting instructions below.
4. Edit the page, and commit.

You are done!

Next, what happens is that:

1. We receive your pull request.
2. We might edit the information for consistency with the other entries.
3. We regenerate the online pages using our scripts.

## Formatting

Please use regular [Markdown syntax](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

The lines containing the word "instructions" will be discarded.

### Embedding videos

Add a Youtube URL on a line by itself to embed a video. (This will work
only after postprocessing; it will not show up in the Wiki)

The URL should be in the form:

    https://www.youtube.com/watch?v=<VIDEO-ID>

For example:

    https://www.youtube.com/watch?v=QDvXHNtYbBA


## Tip: cloning and editing the wiki locally

For advanced users, you can also clone the wiki locally, by using:

    git clone git@github.com:AndreaCensi/robot-design-game-extra.wiki.git

Then you can edit / commit / push (or pull request) your changes, or send a patch.

## Contributing new cards

This wiki does not allow you to edit the text appearing on the card itself,
or to add new cards. To do those things, please [follow the instructions
on the main site][contribute].

[contribute]: http://robot-design.org/contribute

# List of decks and booster packs produced so far

These are the decks that were produced so far that have information in this wiki:

- [July 2017 (RSS 2017 edition)](deck-3): 324 cards
- [Booster pack for RSS 2017 workshop](deck-4) on [Automated Robot Design](http://minimality.mit.edu).
