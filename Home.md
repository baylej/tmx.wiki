A portable C library to load [tiled](http://mapeditor.org) maps in your games.

## Dependencies

This project depends on [LibXml2](http://xmlsoft.org) and [Zlib](http://zlib.net/)(optional).

## Data-Structure

See the [TMX map format reference page](http://doc.mapeditor.org/reference/tmx-map-format/).

![Describes the datastructure with an UML-like diagram.](http://i.imgur.com/yZBB3Xu.png)

View [fullres](http://i.imgur.com/yZBB3Xu.png).

## Usage

```c
#include <tmx.h>

int main(void) {
  tmx_map *map = tmx_load("path/map.tmx");
  if (!map) {
    tmx_perror("tmx_load");
    return 1;
  }
  /* ... */
  tmx_free(map);
  return 0;
}
```

See the dumper example (`examples/dumper/dumper.c`) for an in-depth usage of TMX.

## Compiling

This project uses [cmake](http://cmake.org) as a *build system* builder.
You can either use cmake, ccmake or cmake-gui.

You can disable ZLIB(compression) support by setting `WANT_ZLIB` to *off*.

### On linux :

    mkdir build
    cd build
    cmake ..
    make && make install

### On windows :

See the [Building on windows](wiki/Building-on-windows) wiki page.

## Thread Safety

Both LibXML2 and Zlib are thread safe.
TMX is thread safe except its `tmx_strerr` function, which uses a global to store the error message.