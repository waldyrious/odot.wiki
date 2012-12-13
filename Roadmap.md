### Version 1
* Simple outliner (tree-like, hierarchical text viewer/editor)
* Single-user implementation
* Reads data from a JSON file using ajax; uses a server-based script to periodically write to the file.
* Works well on mobile phones, with large enough target areas for finger-based manipulation.
    * Using [device.js](https://github.com/borismus/device.js) or alternatives
    * Inspiration: [Clear](http://www.realmacsoftware.com/clear/), ...
* User interaction:
<table>
  <tr>
    <td><b>action</b></td>
    <td><b>keyboard</b></td>
    <td><b>mouse</b></td>
    <td><b>finger</b></td>
  </tr>
  <tr>
    <td>edit item in-place<sup>[1]<sup></td>
    <td>F2</td>
    <td>double-click</td>
    <td>double-tap</td>
  </tr>
  <tr>
    <td>mark item as done<sup>[2]<sup></td>
    <td>Space</td>
    <td>click</td>
    <td>tap</td>
  </tr>
  <tr>
    <td>move item around</td>
    <td>Ctrl+arrows; tab/shift+tab</td>
    <td>mousedown+drag-n-drop</td>
    <td>tap-hold+drag-n-drop</td>
  </tr>
  <tr>
    <td>add new item</td>
    <td>Enter</td>
    <td>click between two items?</td>
    <td>pinch-spread?</td>
  </tr>
  <tr>
    <td>delete item<sup>[3]<sup></td>
    <td>Del+Enter (requires confirmation)</td>
    <td>click between two items?</td>
    <td>pinch-spread?</td>
  </tr>
  <tr>
    <td>scroll list</td>
    <td>PgUp/PgDn</td>
    <td>Scroll mouse / use scrollbar</td>
    <td>tap+drag</td>
  </tr>
  <tr>
    <td>expand/collapse</td>
    <td>Ctrl+right / Ctrl+left</td>
    <td>click plus sign</td>
    <td>tap plus sign</td>
  </tr>
</table>
    1. as in [Workflowy](http://workflowy.com). See also: http://html5demos.com/contenteditable
    2. strikethrough / fade out...
    3. if item has children, a dialog will ask whether to delete or detach them


### Version 2
* JSON file stored in Dropbox:
    * Read/write using [Dropbox API](https://www.dropbox.com/developers/reference/api)
        * [dtjm/opensource.textdropapp.com](https://github.com/dtjm/opensource.textdropapp.com)
        * [joemccann/dillinger](https://github.com/joemccann/dillinger)
        * [kenotron/sourcekit](https://github.com/kenotron/sourcekit/)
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
* Desktop ([AppJS][]) & mobile apps ([PhoneGap][]), to allow [offline][] access
    * HTML+CSS+JS codebase should be mostly reusable
* More sync providers (Google Drive, MS SkyDrive, Ubuntu One, iCloud/iDisk, Box.net, others?)
* ...

[MLO]: http://www.mylifeorganized.net/Video/Screencast-Overview.htm
[AppJS]: https://github.com/appjs/appjs
[PhoneGap]: http://phonegap.com/
[offline]: http://blog.joelambert.co.uk/2012/11/26/offline-first-a-better-html5-user-experience/