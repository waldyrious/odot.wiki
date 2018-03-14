# v1: barebones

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
    <td><b>keyboard</b><sup>[5]<sup></td>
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
    <td>Ctrl+arrows<sup>[3]</sup>; tab/shift+tab</td>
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
    <td>delete item<sup>[4]<sup></td>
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
3. Checkvist doesn't apply ctrl+arrow before item is created, but tab does work
4. if item has children, a dialog will ask whether to delete or detach them
5. To keep in mind: [J, K, or How to choose keyboard shortcuts for web applications](https://medium.com/@sashika/j-k-or-how-to-choose-keyboard-shortcuts-for-web-applications-a7c3b7b408ee)

# v2: multiple users

* Outline stored in Dropbox (like the defunct [Fargo](http://web.archive.org/web/20170707123548/http://fargo.io:80/)):
    * Read/write using [Dropbox API](https://www.dropbox.com/developers/reference/api)
        * [dtjm/opensource.textdropapp.com](https://github.com/dtjm/opensource.textdropapp.com)
        * [joemccann/dillinger](https://github.com/joemccann/dillinger)
        * [kenotron/sourcekit](https://github.com/kenotron/sourcekit/)
        * [Dropbox API v2 explorer](https://dropbox.github.io/dropbox-api-v2-explorer/)
    * Fully client-side.
    * Format will likely be a human-readable (but machine parseable) text file (JSON), perhaps with an OPML copy generated at the same time or on-demand (export), backed by a sqlite database (for completed tasks, deleted tasks, previous versions of current tasks, etc.).
        * More details [here](https://github.com/waldyrious/odot/wiki#human-readable-text-format).
    * Bonus: multiple accounts possible (Dropbox account required)
    * Bonus: user data remains in their full ownership, nothing is stored on the server
    * Bonus: version control of the JSON file

# v3: more features

* Hoisting (zooming into a branch) using a dedicated button (magnifier icon?) (as in Workflowy)
* Priority

# v4: time-based features

* Add "agenda" view (maybe use tabs, as in [MyLifeOrganized][MLO])
    * auto-advance (as in [TeuxDeux](http://teuxdeux.com))
* Recurring tasks
* Effort (hours)
* Due dates
* Automatic sorting by importance (due date + priority)

[MLO]: http://www.mylifeorganized.net/Video/Screencast-Overview.htm

# v5: offline

* Desktop ([AppJS][]) & mobile apps ([PhoneGap][]), to allow [offline][] access
    * HTML+CSS+JS codebase should be mostly reusable

[AppJS]: https://github.com/appjs/appjs
[PhoneGap]: http://phonegap.com/
[offline]: http://blog.joelambert.co.uk/2012/11/26/offline-first-a-better-html5-user-experience/

# future

* More sync providers (Google Drive, MS SkyDrive, Ubuntu One, iCloud/iDisk, Box.net, others?)