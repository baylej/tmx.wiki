# Frequently asked questions

### Can I incorporate TMX's source files directly in my project?

Yes. And it should work as-is without anything else to do.

### Is there compatibility issues between versions of this library and versions of Tiled

Short answer: yes.

Long answer: Yes and no, [every releases](https://github.com/baylej/tmx/releases) has a target Tiled version but this library should be able to load map created with older version of Tiled (an incompatibility exists with older version since [v0.13](https://github.com/baylej/tmx/releases/tag/tmx_0.13)).

### GCC: I get a relocation error when linking against static libraries from distribution!

If you get this error:
```bash
ld: libz.a(inflate.o): relocation R_X86_64_32S against `zcfree' can not be used when making a shared object; recompile with -fPIC
libz.a: error adding symbols: Bad value
```
Link with this option: -static

### What are code style guidelines for this project?

Tabs for indenting, spaces for aligning.