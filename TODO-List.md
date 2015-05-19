# You want to contribute

### Fix open issues

Pick an open issue and fix it: [Issues](https://github.com/baylej/tmx/issues).

### Add support for new data

See the [TMX Map Format](https://github.com/bjorn/tiled/wiki/TMX-Map-Format).

Tiled 0.11.0
* Added `hexagonal` to the supported values for the `orientation` attribute on the map element. This also adds `staggerindex` (even or odd) and `staggerdirection` (rows or columns) and `hexsidelength` (integer value) attributes to the map element, in order to support the many variations of staggered hexagonal.
* The `staggerindex` attribute is now also supported when using the staggered map orientation.
* Added an `id` attribute to the object element, which stores a map-unique ID of the object.


Tiled 0.10.0
* `<object>` `rotation` attribute (The rotation of the object in degrees clockwise (defaults to 0))
* `<map>` tile `renderorder` attribute (`right-down` (the default), `right-up`, `left-down` and `left-up`)