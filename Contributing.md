# You want to contribute

### Fix open issues

Pick an open issue and fix it: [Issues](https://github.com/baylej/tmx/issues).

### Add support for new data

See the [TMX Map Format](http://doc.mapeditor.org/reference/tmx-map-format/).

### Add an API

The API and ABI of libTMX is broken every time the major and/or minor component of the version number is incremented.
To propose a more stable API, a new header *tmx_api.h* could be added, that header should not require the inclusion of *tmx.h* and should contain only typedefs and functions.
Therefore, instead of using an ever changing data structure, a user could use fixed getter functions.