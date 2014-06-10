Loads **.tmx** [tiled](http://mapeditor.org) maps in your games.

TMX is intended to be included in your project, then you should add your variables in the structures like bitmap pointers and whatever you need.

## Dependencies

This project depends on [Zlib](http://zlib.net/), [Jansson](http://www.digip.org/jansson/) and [LibXml2](http://xmlsoft.org).

## Compiling
This project uses [cmake](http://cmake.org) as a *build system* builder.
You can either use cmake or cmake-gui.

You can disable XML support by setting `WANT_XML` to *off*, the same way with `WANT_JSON` you can disable JSON support.

### On linux :

    mkdir build
    cd build
    cmake ..
    make && make install

### On windows :

See the [Building on windows](wiki/Building-on-windows) wiki page.

## Usage

```c
#include <tmx.h>

int main(void) {
  tmx_map map = tmx_load("path/map.tmx");
  if (!map) {
    tmx_perror("tmx_load");
    return 1;
  }
  /* ... */
  tmx_free(map);
  return 0;
}
```

## Thread Safety

Jansson, Zlib and LibXML2 are all thread safe.
TMX is thread safe except its `tmx_strerr` function, which uses a global to store the error message.