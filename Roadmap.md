### Version 1
* Simple outliner (tree-like, hierarchical text viewer/editor)
* Single-user implementation
* Reads data from a JSON file using ajax; uses a server-based script to periodically write to the file.
* User interaction:
    * Click/tap: mark item as done (strikethrough, fade out)
    * Double-Click/tap: edit item in-place (as in [Workflowy](http://workflowy.com))
    * Click-drag: drag-n-drop item around the tree
    * Keyboard navigation (as in [Checkvist](http://checkvist.com))
* Works well on mobile phones, with large enough target areas for finger-based manipulation.
    * Using [device.js](https://github.com/borismus/device.js) or alternatives
    * Inspiration: [Clear](http://www.realmacsoftware.com/clear/), ...

### Version 2
* JSON file stored in Dropbox:
    * Read/write using [Dropbox API](https://www.dropbox.com/developers/reference/api)
    * Fully client-side.
    * Bonus: multiple accounts possible (Dropbox account required)
    * Bonus: user data remains in their full ownership, nothing is stored on the server
    * Bonus: version control of the JSON file
* More features:
    * Hoisting (zooming into a branch) using a dedicated button (magnifier icon?) (as in Workflowy)
    * ...

### Version 3
* Add "agenda" view (maybe use tabs, as in [MyLifeOrganized][MLO])
    * auto-advance (as in [TeuxDeux](http://teuxdeux.com))
* Recurring tasks
* Effort (hours)
* Due dates
* Priority
* Automatic sorting by importance (due date + priority)

### Future
* Desktop ([AppJS][]) & mobile apps ([PhoneGap][]), to allow offline access
    * HTML+CSS+JS codebase should be mostly reusable
* More sync providers (Google Drive, MS SkyDrive, Ubuntu One, iCloud/iDisk, Box.net, others?)
* ...

[MLO]: http://www.mylifeorganized.net/Video/Screencast-Overview.htm
[AppJS]: https://github.com/appjs/appjs
[PhoneGap]: http://phonegap.com/