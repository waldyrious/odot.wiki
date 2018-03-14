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
5. keep [this](https://medium.com/design-ux/a7c3b7b408ee) in mind

#v2: 