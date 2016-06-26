# Writemonkey 3

*This document is work in progress. Things may change!*
*Last updated: June 8, 2016*

## Why Writemonkey 3

Writemonkey 3 is a new incarnation of original Windows only WM that has been around since 2006. 10 years old and still kicking. It is quite possible that WM was the first general use text editor with full markdown support (do prove me wrong if not true). It was also among first distraction free editors out there. WM2 will continue to be available for download, but won't be developed any further.

WM3 is available for all three major OS platforms - Windows, OSX and Linux and this is something that couldn't be done with the old code base. Also, hi-res displays are becoming main stream an WM2, without unreasonable makeover, just isn't ready for that. 

WM3 still serves the same purpose - no-nonsense, no-hassle, plain text, minimal interface, distraction free word processor for writers. Although it has some editing (and publishing) capabilities it's primary function is writing. Not editing, not publishing and not sharing on social networks.

## Current state & road map

At this stage Writemonkey 3 is totally usable but far from done. That is a good thing, it means it is evolving. I (the author) am using WM3 exclusively for all my writings and I don't look back. But that's me - it's possible that you'll miss some WM2 feature or prefer the old implementation of something.

Some more or less important modules are missing at the moment (June 2016): 

- File system support (database support only at this point!)
- Some kind of project management
- Export & convert module
- Some kind of cloud synchronization mechanism

All or at least some of these will be available for the first regular release. Feedback on how to go with those is highly appreciated!

**Major goals for first tests in June 2016:**

- Detect and kill bugs
- Evaluate existing features
- Find out which (currently missing) features are indispensable and which are not that important
- Acquire general feedback about usability and look&feel of new incarnation

For bug reports, feature suggestions and general discussions, please use project's GitHub issues page:

<https://github.com/writemonkey/wm3/issues>


## Setup / installation

Currently (June 2016) there is no special installation procedure available. All you have to do is download a zip file for your OS and unzip it's content somewhere on your disk. To run wm3:

- on Windows run `writemonkey3/nw.exe` file
- on OSX run `writemonkey3/nw.app` file
- on Linux run `writemonkey3/nw` file

> Icon files are included but you must (on Windows) create a shortcut to nw.exe and then assign the included `.ico` file to it.

> Final release will feature proper installer for each platform.

### Storage

Your documents are stored in single database file in the default local application data directory.

- Windows: `c:\Users\[user]\AppData\Local\Writemonkey 3\writemonkey3_sheets` 
- OSX: `/Users/[user]/Library/Application Support/Writemonkey 3/writemonkey3_sheets`
- Linux: `/var/local/Writemonkey 3/writemonkey3_sheets`

## Settings file

General settings are stored in plain text file `settings_main.json` (JSON format) in `setting` directory. It is recommended that you don't modify this file, but copy your changes in `settings_main_user.json` that resides in the same directory.

**Example:** If you want to change font for plain text printing, copy from `settings_main.json`:

```json
"plain_text_print_font": "Courier New, monospace",
"plain_text_print_font_size": "1em",
```

and save changes in `settings_main_user.json`:

```json
"plain_text_print_font": "Arial",
"plain_text_print_font_size": "0.8em",
```

Be careful when editing settings file - it must be a valid json file:

```json
{
	"propertie1": "value",
	"propertie2": "value",
}
```

> Each property (except last one) in the file must end with a coma.
> Restart Writemonkey after you modified the settings file.


## Markdown

Writemonkey 3 is fully markdown compliant. For now it supports GitHub flavor that features some additional goodies. Short guide is available here:

<https://guides.github.com/features/mastering-markdown/>

There are two additional syntax rules you can use in wm3:

**Comments** - commenting as implemented in Writemonkey is a simple yet powerful concept known to all computer programmers. It is used for two main purposes: a) adding comments to code elements or b) for commenting out (disabling) certain parts of code with an option to easily enable them again later. Writing text is not that different process so I dare to argue that a writer should benefit too (from a and b). You can mark parts that need further attention or some other kind of "note-to-myself" comments. Or you can comment out some parts of text – if you are over your word count limit, but still want to keep deleted parts in your original text document, for example. Or you can comment out alternative sections of your story. You may want to use them later.

To comment out whole paragraph, prepend it with two forward slashes. For parts within paragraphs (inline comments), surround part of text with two slashes at both ends. You can also use `F9` shortcut to toggle comment (paragraph or selection).

**Meta data** - wm3 also supports document meta data, part of multimarkdown standard (See Document meta data)

## Command palette

Command palette is substitution for classic drop down menus that wm3 lacks. It contains all wm commands and can be used with keyboard or mouse.

Open command palette with `Ctrl+Shift+P` on Windows and Linux or `Cmd+Shift+P` on Mac. With mouse you can open it by right clicking the top most edge of application window.

If you want, for example, to change writemonkey theme, open command palette and type `the`. Three letters are enough to get `View: Set Themes and UI Filters` as your first choice. Hit enter and you'll see all available themes. Use up/down arrow key to navigate to the item you want or, if the list is too long, start typing the name of the theme to filter the list. Select with enter.

When in second level list, use `ESC` or `left arrow key` to go back to the first level.

> Many command palette items are also tied to keyboard shortcuts, so if you remember what the key combo is, you don't need to use it at all. Some commands don't have keyboard shortcuts - in that case command palette is the only way to go. In any case, you'll be using `Ctrl+Shift+P` a lot in wm3!


## Font size and text area width

Fonts and font sizes are defined in a css files for each theme separately. WM3 comes with 3 bundled fonts - *Liberation Mono*, *Vera Mono* and *Hack*. These are all mono space fonts, similar but with subtle differences, especially suitable for screens. Of course you can use other (installed) fonts, you just need to adjust theme file(s) in themes folder. (See Themes section)

Font zoom and text area width can be adjusted when wm is running.

To set font zoom factor: Hold `Alt + scroll wheel`
To set text area width: Hold `Ctrl + scroll wheel`

You can also hold both, `Alt` and `Ctrl` to adjust both settings at the same time.

### Font zoom and text area width defaults

Use `Ctrl+0` shortcut to reset font zoom and text area width to their default values.

Both values can be set for full screen mode and for window mode separately:

Go to full screen (`ESC`) and adjust font zoom and text area width to your liking as described above. Then open command palette (`Ctrl+Shift+P`) and select `Lock Current Zoom as default`. Repeat that for window mode.

## Distraction free mode

`Shift+ESC` toggles between window mode and distraction free mode. In distraction free mode wm goes full screen, all panes are hidden and the font size and text area width are set to their default (predefined) values. Hit `Shift+ESC` again to exit distraction free mode - exit full screen, show panes and adjust font zoom and text area width accordingly.

## Typewriter scrolling

Typewriter scrolling is an ergonomic feature that will keep cursor fixed at certain vertical position of the screen. With traditional scrolling your text scrolls from top to bottom until it reaches lower edge of the screen. Eventually you will end up constantly looking down at the last line which is not most natural and neck friendly posture. Typewriter scrolling instead will keep your current writing line fixed, text will always scroll up so your eyes never have to stray too far from one spot.

You can adjust typewriter scrolling position to your liking:

Put the cursor to desired vertical position on the screen, open command palette and select `Lock Typewriter Scrolling at Cursor Position`.

## Info bar

Info bar is located at the bottom of the screen and shows document name, word / character count and current time.

Info bar can be either always visible or auto hidden when writing and only shown after N seconds of inactivity. Set this in settings file by adjusting:

	"infobar_autohide": true/false,
	"infobar_autohide_delay": 2000, (in milliseconds)

> Info bar is not customizable at this point (June 2016).

## Themes & Filters

Writemonkey 3 themes are stored in `writemonkey/themes` directory. Each theme is represented by a single .css file that contains definitions for colors, fonts, sizes etc. Themes only affect editor area. Document pane, module pane + some other elements (like command palette) are not affected by them.

To change default theme, open command palette and select `Set Themes and UI filters` command. The list of available themes will pop-up. 

Basic knowledge of stylesheet language (CSS) is needed to edit existing or create new wm3 themes. See <www.w3schools.com/css/> for some info on that.

**Quick example:**

You want to change background and text color in default theme. Open `wm-default.css` file in any text editor and find `$wm-ui-general` and `$wm-editor` definitions.

```css
$wm-ui-general {
	background-color: #e7e7e7;
	font-family: Arial, sans-serif;
}

$wm-editor {
	font-family: 'Hack Mono Regular';
	font-size: 16px;
	line-height: 1.8em;
	height: 100%;
	background: transparent; 
	color: #5f5f5f;
}
```

Provide new color values for `background-color` property in `$wm-ui-general` selector and for `color` property in `$wm-editor` selector. Save theme and reload it via command palette.

> At this time (June 2016) existing themes need a lot of refining. Please fell free to make modifications or create new ones. Best themes will be bundled with WM3 regular release.

### Filters

Filters affect everything in Writemonkey window not just editor area as themes do. They work very similar as filters in Photoshop. Filter `Inverse` for example will inverse brightness of all elements, so your existing light theme will become dark and vice versa.

To apply a filter, open command palette, find and select `Set Themes and UI filters` and select one from the list. Play around to see what you'll get by applying filters to different themes.

Filter schemes are defined in `settings/settings_main.json` file. Find `ui_filter_schemes` definition to adjust them. 

More info on filters: 
<http://www.w3schools.com/cssref/css3_pr_filter.as>

> **Caution:** On older systems extensive usage of filters may affect responsiveness and font rendering. You can always disable all filters with `Reset all Filters` command.

**Brightness & Sepia**

Those two filters can be adjusted separately via keyboard shortcut and are great for on-the-fly adjusting your viewport for different lighting environments. When the sun is down you shouldn't be staring at the immensely bright (blue) computer screen, instead, your displays lighting should become warmer and softer (yellow), mimicking the lighting in your room. 

Use `Alt + Shift + S` to rotate sepia filter and `Alt + Shift + B` to adjust brightness.

## Export & templates

Exporting your documents to other formats is currently not part of wm's core features, but there is a Preview plugin that offers basic markdown previewing and exporting. Open command palette and search for `Export` to see available options.

Export templates are available in `templates` directory as regular CSS files.

> At this time (June 2016) existing templates need a lot of refining. Please fell free to make modifications or create new ones. Best export templates will be bundled with WM3 regular release.

## Project & Document pane

Toggle document/project pane by clicking left most edge of the window. Within that click arrow icon at the bottom of document pane to toggle project pane visibility.

At this point (June 2016) project pane only sports basic stuff as project management is not yet implemented in this beta release. 

Document pane features chronologically ordered document list with last modified documents at the top of the list. Each document tile shows:

- Document name
- Relative time (last saved)
- Word count
- Tags & colors (if provided in meta data)
- Little progress bar (if meta data contain `goal` element)
- Number of open tasks (if document contains unchecked to-do items)

### Document filtering

Document filtering is very basic at this point. There is no full text search, you can only filter by document name and tags.

To filter by tags, prepend tags with a hashtag (`#`). For example:

	#draft

will only show documents that contain `draft` tag. To filter by color, use `#color_name`, for example:

	#red

will only show documents marked with a tag `red`.

> Use `rainbow` tag to quickly mark document with a full specter of colors. I don't know why one should use that, but it's there :)


## Jumps

Access jumps pane by clicking the compass icon in document pane on the left side of the screen. Jumps help you navigate longer, more structured documents. Click jump item to instantly show it's location in the document (you can also use keyboard up/down keys). Jumps currently show following items:

**Headings**
All paragraphs marked with #, ## ... Headings are represented in a tree structure and are numbered. A birds eye view to your entire document.

**Bookmarks**
All paragraphs that contain a bookmark previously added with `Ctrl+F2`. Bookmarks are represented with red bookmark icon.

**Comments**
All paragraphs that start with two forward slashes (blue balloon icon) and paragraphs that contain an inline comment (purple balloon icon).

**Deletes / strikes**
All paragraphs that contain deleted text (~~this is striked text~~). represented by red x icon.

**Collapsed ranges**
Parts of text that are folded / collapsed are represented by black "shrink" icon. (see Folding).

**Tasks**
Tasks / to-do items: 

```
- [ ] to-do
- [x] done
```

are represented with orange note icon.

Jump list can be filtered using filter field at the top. Nothing fancy, just single word filter queries.

> Jumps are not customizable at this point. In the future versions it will be possible to add custom jump masks.


## Keyboard shortcuts

> Keyboard shortcuts are not customizable at this point (June 2016).

> Keyboard shortcuts below are valid for Windows and Linux users. Mac users should use Command key `⌘` instead of Ctrl!

### General shortcuts

- `ESC` - Toggle full screen
- `Shift + ESC` - Toggle distraction free mode
- `Ctrl + Shift + P` - Open command palette
- `Ctrl + N` - New document
- `Ctrl + S` - Save Document
- `F7` - Toggle spell checking on / off
- `F12` - Show or toggle right pane modules
- `Ctrl + Q` - Quit / Close Writemonkey
- `Alt + Shift + S` - Rotate sepia filter
- `Alt + Shift + B` - Rotate brightness filter
- `TAB` - Focus editor when not in focus
- `Ctrl + 0` - Reset zoom

Mouse related:

- `Alt + scroll wheel` - Set text zoom factor
- `Ctrl + scroll wheel` - Set text area width
- `Ctrl + Alt + scroll wheel` - Zoom in / out

### Navigation

- `Ctrl + left / right` - Jump word left, right
- `Ctrl + Shift + left / right` - Moving around and selecting
- `Ctrl + K,C` - Scroll to selection / cursor
- `Alt + Left/Right` - Jump to start / end line

### Selecting with mouse

- `Double click` - Select word
- `Triple click` - Select paragraph
- `Alt + drag` - Column select / add cursor for each line
- `Ctrl + click` - Add another cursor
- `Ctrl + drag` - Add another selection

### Folding

- `Ctrl + 9` - Toggle fold/unfold all headings (markdown)
- `Ctrl + 8` - Toggle fold/unfold current heading (markdown)
- `F5` - Toggle collapse range (paragraph or selection)
- `F6` - Toggle segment focus (paragraph or selection)


### Editing

- `Ctrl + C` - Copy line / selection
- `Ctrl + Shift + C` - Copy All
- `Ctrl + X` - Cut line / selection
- `Ctrl + V` - Paste
- `Ctrl + A` - Select all
- `Ctrl + D` - Select next occurance
- `Ctrl + Enter` - Insert line after
- `Ctrl + Shift + Enter` - Insert line before
- `Ctrl + Shift + ↑` - Move line up
- `Ctrl + Shift + ↓` - Move line down
- `Ctrl + L` - Select line - Repeat to select next line
- `Ctrl + Shift + K` - Delete Line
- `Ctrl + K,K` - Delete from cursor to end of line
- `Ctrl + K,Backspace` - Delete from cursor to start of line
- `Ctrl + Shift + D` - Duplicate line / selection
- `Ctrl + J` - Join line below to the end of the current line
- `Ctrl + Z` - Undo
- `Ctrl + U` - Soft undo
- `Ctrl + Y` - Redo
- `Ctrl + K,U` - To Uppercase
- `Ctrl + K,L` - To Lowercase
- `Ctrl + T` - Transpose (switch characters surrounding cursor)
- `F9` - Comment / uncomment line or selection
- `F8` - Strike / unstrike line or selection
- `Ctrl + B` - Bold (markdown)
- `Ctrl + I` - Italic (markdown)
- `Ctrl + O` - Code (markdown)
- `Ctrl + backspace` - Delete word left
- `Ctrl + delete` - Delete word right

### Find & Replace

- `Ctrl + F` - Find
- `Ctrl + H` - Find and replace
- `F3` - Find next
- `Ctrl + F3` - Find under
- `Shift + Ctrl + F3` - Find under previous
- `Alt + F3` - Quick find / select all
- `Ctrl + 1` - Quick mark all

### Repository

- `Shift + Ctrl + M` - Move paragraph / selection to repository
- `Shift + Ctrl + E` - Copy paragraph / selection to repository

### Bookmarks

- `Ctrl + F2` - New bookmark
- `F2` - Go to next bookmark
- `Shift + F2` - Go to previous bookmark
- `Shift + Ctrl + F2` - Clear all bookmarks


## Repository

Repository in wm3 is a mixture of old wm2 plain text repository and corkboard plugin. It is very versatile and can be used any way you want. There is no right or wrong way. Use it as to-do list, for notes and comments, maybe for storing previous (backup) versions of main text or for storing parts that are not yet ready to go into main document ...

Open repository by clicking right most edge of the application window, then select Repository by clicking little arrow at the top. Alternatively you can hit `F12` to toggle between all registered panes (repository is one of them).

Every document has it's own repository that can host any number of text snippets of any length.

### Create new repository item

You can do that in many different ways:

**From existing text in the document:**

Select a block of text, right click it and choose `Move to repository` or `Copy to repository`. There are also shortcuts for that: `Ctrl+Shift+M` = move, `Ctrl+Shift+L` = copy. Mac users must use `Cmd` instead of `Ctrl`, like for everything else. If nothing is selected, those commands will act on current paragraph.

Text can be freely dragged from repository to main text and vice versa. Select block of text in the document and drag it into repository window. Hold `Ctrl` to copy on Windows and Linux or `Alt` on a Mac (default is always move). You can drop text on existing item or on empty space, it makes no difference, a new item will be created at the top of the list. When you drop snippet into the document it is shown as a placeholder for collapsed region (See Text folding). Click it to expand the text.

**From other applications:**

If you want to store text from other applications, the best way to go is via clipboard. Copy at source and use `New from clipboard` in repository (right click repository window). Alternatively you can also drag&drop selected text from other apps into repository.

### Repository item types

#### Snippets of text

Repository can host text snippets of any length, it might be a short paragraph or a whole book. No limits here. Normal text snippets are represented with grey background color.

If snippet starts with `#`, the first paragraph will be shown bolded. That way you can name your snippets if you want.

#### Comments

The only difference between normal text snippet and a comment is that the text, like in documents, starts with two forward slashes. In repository comments are represented with a light yellowish background color.

#### Links

Repository can also host links (URLs). When clicked, stored link opens in default browser.

To store a link, copy any URL to the clipboard, right click repository window and select `New from clipboard`. The link will be stored in markdown format:

	[](https://en.wikipedia.org/wiki/Monkey)

If link name is provided later on:

	[About monkeys](https://en.wikipedia.org/wiki/Monkey)

it is used as the caption for the link item. If not, part of actual URL is shown.


#### Images

Repository can also hold local or remote image **links**. To store image in repository copy it's link (not the actual image!), right click repository window and select `New from clipboard`. Writemonkey will recognize the image link and show it.

When added to repository the link is converted to markdown image link, so

	http://domain.com/image_name.jpg

will become

	![](http://domain.com/image_name.jpg)
	
Like everything else in repository, you can drag image to the  main text.

Links to local images must start with `file://`, for example:

	file://c:/some_dir/photo.jpg

will become:

	![](file://c:/some_dir/photo.jpg)

> Currently only images with extensions jpg, jpeg, gif or png are supported.

#### Macros

Macros are actually mini plugins that can reside in the repository. When clicked the content that is actually a javascript code is executed. Macro must start with:

	/* Macro name */

and must be followed by a valid code. For example:

```javascript
/* Google lookup */
var e = _editor;
var r = "https://www.google.com/?#q=";
if (e.somethingSelected()) {
	var q = e.getSelection();
} else {
	var w = e.findWordAt(e.getCursor());
	var q = e.getRange(w.from(), w.to());
}
q = q.replace(/ /g, "+").trim();
opener(r + q);
```

This macro will, when clicked, fetch the word under the cursor (or selection) and show google search results in default browser. A lot like lookups in wm2.

You can easily adapt it for other sources, just replace the first line with some other URL mask:

```javascript
var r = "https://en.wikipedia.org/w/index.php?search=";
```

> There is no plugins API documentation at this point (June 2016) but it will be available later on)


### Available snippet actions

#### Reorder snippets 
by dragging them with a mouse. Always drop 
one item on existing one.

#### Right click snippet
to get context menu for that item. The options are:

**Mark with color** - Choose one of predefined colors to mark the snippet. Assign meanings to colors however you like. If you don't like predefined colors, set your own in settings file by modifying `repo_item_colors` field.

**Toggle strikethrough** - You can use this to additionally mark the item. For example if snippet is a to-do item, mark it as done that way.

**Make bigger.** - Show more text in bigger tile. Double clicking the snippet will have the same effect.

**Set as global** - Global snippet is visible in every document, no matter where it was created. That way you can have links or macros always visible. You'll recognize global snippet by dark right edge. If you make global snippet local again it will be linked to the current document and not the one that was created in.

**Copy text** - Put content of the snippet in clipboard. Content is always plain text.

**Move to document** - Move snippet to the document (at current cursor position). Actually it is much better to just drag it there.

**Edit** - Show complete snippet and make it editable. You can also `Ctrl click` it. When done editing, right click and choose `Save&close`. Or `Ctrl click` or hit `Ctrl+Enter`.

**Delete** - permanently remove snippet.

### Repository filtering 

By default you only see snippets that belong to the current document and global snippets. When using filter field at the top of the list, you are filtering all snippets in database, not just local ones. Use single asterisk `*` to actually show all stored snippets.

> Filtering is very basic at this point, you can't use compound queries with operators etc., only simple single strings. 


## Text folding

Folding is all about temporarily hiding parts of text in your document. Hidden text remains a part of the document i.e. it affects word count but it is neatly packed and out of your sight.

There are three kinds of folding in wm3: Headers folding, Collapsed ranges and Segment focus.

### Folding headers 

Markdown headers (paragraphs that start with #, ## ...) can be folded by clicking little arrow that appears next to them. That way you can hide the content of the whole section and only keep the header/title visible. Great for outlining and document structuring.

To fold or unfold header under the cursor use `Toggle Fold/Unfold Heading` from command palette or via `Ctrl+8`.

You can also fold or unfold all headers in the document at once using `Toggle Fold/Unfold All Headings` or just by `Ctrl+9`.

Folded headers are persistent i.e. saved as document meta data.

> There is a theme `wm-outlining` that shows header levels in different colors so you can easily spot them out. To enable it, open command palette and find the theme in themes sublist.


### Collapsed ranges

You can select a part of the text and use `F5` to replace that part of text with a placeholder. That way you can temporarily hide text in a document. If nothing is selected `F5` will affect current paragraph. You can also collapse regions using context menu (right click) or with command palette. You can unfold the placeholder by clicking on it or simply by hitting `F5` again (*toggling*).

Collapsed ranges are persistent i.e. saved as document meta data.

> You can see placeholder in action if you drag item from repository to the document.

### Segment focus

Segment focus will hide everything but selected text. Use `F6` to enter focus mode. If nothing is selected only current paragraph will remain visible. Hit `F6` again to exit focus mode. You can also click the 3 dots icon at the top of the wm window.

Segment focus is great if you want to give full attention to a single snippet of text and temporarily forget about everything else in your document. It's a great psychological trick you can do on yourself.

Segment focus is not persistent i.e. documents will always open with segment focus off even if it was on when document (or application) was closed. 



## Document meta data

You can add meta data to every document. Meta data must be placed at the top of the document (literally the first line) and can span multiple lines. Wm will recognize those lines and syntax highlight them according to the current theme. Each meta data field must have the following structure:

	field_name: value

At the moment following field names are supported:

	name: This is document name

If name field is present, it's value will be used for the document name. If absent, first heading (#) will be used. If there is no marked headings in the doc, the beginning of the first paragraph will be used.

	tags: tag1 tag2 red blue

You can mark your document with any number of tags that can later be used to filter your document list. Tags can be any word you like, but if you use one of the standard color names, the tag will be represented with a little color mark. See list of available colors: <http://www.w3schools.com/colors/colors_names.asp>.

	goal: 10000

Use goal name to set the word count limit for that document. If this meta data item is included, the progress bar will become visible under the info bar.

	due: Jul 20 2016

This will set the due date for the document. (*Current status: due date will be saved with your document, but it is not yet used anywhere at the moment.*)



## Search, replace

Searching and replacing in wm3 is simple and straightforward. To get a list all available commands and their shortcuts, filter for `search` in command palette.

All search matches will be highlighted and their positions marked on the scrollbar. To hide them just start another search and hit escape.

### Using regular expressions

If you need to perform more complex searches, you can use regular expressions. Surround your search query with 2 forward slashes `/regex_query/` Example:

	/^Mary/

will only find Mary at the beginning of the paragraph.

### Selection matches

One quick way to search for text is using `Show Selection Matches` command. 

Select a block of text and hit `Ctrl/Cmd+1`. If nothing is selected, word under the cursor is used. All matches in a document will be highlighted and their positions marked on the scrollbar. To hide matches hit `Ctrl/Cmd+1` again.

## Spell checker

Writemonkey 3 features simple spell checker based on Hunspell standard that is used by many big players like Open Office suite, Firefox, Google Chrome and others.

To set the dictionary open command palette and select `Select Spelling Dictionary`. You'll be presented with a list of available dictionaries. Choose one.

You can use `F7` or `Toggle Spelling on/off` via command palette to enable / disable spelling. When enabled misspelled words will appear underlined with a red line. If right clicked, the list of spelling suggestions pops up.

> Adding words to custom dictionary is not yet supported in this preview version (June 2016)

### Adding dictionaries

Writemonkey 3 comes with English dictionary (*en_US*) preinstalled. To add dictionary for your language, do the following:

- Download additional dictionaries pack via <http://writemonkey.com/wm3/wm3-dictionaries-pack.zip> and unzip the file.
- Find the files for your language. You need 2 files for each language - `.dic` and `.aff`. For German language for example, you'll need both `de_DE.dic` and `de_DE.aff` files.
- Put those files into `lang` directory that resides in the main wm3 folder.
- That's it, you can now select the language as described above.


## Sounds

There are 2 kind of sounds in wm3 - white noise sounds and typing sounds. 

To play white noise sound, open command palette and select `Start/Stop White noise Loops`. You'll get the list of available sounds. Select one to start it. Choose `Stop all sounds` to disable.  

> Use white noise sounds for loud environments and focused writing. Like white light, the conglomerate of all light frequencies, white noise is something we hear when there is a lot of background noise of various sources. Sound of the river, wind in the trees, sound of heavy rain ... The positive effects of those sounds on writing process can be two fold: a) they are very comforting and even have kind of hypnotic effect, b) they mask out all other sounds, especially spoken words, even when played in a very low volume. Imagine: you are writing in a café with your laptop and you don't want to be disturbed by conversations around you. Pop up the ear pieces, enable white sound feature and you are in the zone again :)

There are also good old typing sounds available as the *Click Clack* plugin (see Plugins). To enable scheme, open command palette and select `Enable/Disable Typing Sounds`. Then select the scheme from the list. Disable with `Disable Typing Sounds`.


## Plugins

Wm3 plugins are premium feature only available to donors (the same as with wm2). Please donate via paypal, and you'll get a key that will unlock plugin functionality. (*See License*).

There is no plugin API documentation at this point (June 2016).

> If you are a developer and you'd like to create a plugin for Writemonkey 3, please write to *master at pomarancha dot com* for guidance.

> WM2 plugins are not compatible with WM3!

## License
## Resources