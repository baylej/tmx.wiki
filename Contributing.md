# You want to contribute

### Fix open issues

Pick an open issue and fix it: [Issues](https://github.com/baylej/tmx/issues).

### Add support for new data

See the [TMX Map Format](http://doc.mapeditor.org/reference/tmx-map-format/).

### Add a tileset manager

If several maps use the same tileset file (.tsx), tileset data is duplicated in memory. A tileset manager would store data from external tilesets and be in charge of loading external tilesets, returning the already loaded data if asked.