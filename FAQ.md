# Frequently asked questions

### What are code style guidelines for this project?

Tabs for indenting, spaces for aligning.

### Can I incorporate TMX's source files directly in my project?

Yes. And it should work as-is without anything else to do.

### GCC: I get a relocation error when linking against static libraries from distribution!

If you get this error:
```bash
ld: libz.a(inflate.o): relocation R_X86_64_32S against `zcfree' can not be used when making a shared object; recompile with -fPIC
libz.a: error adding symbols: Bad value
```
Link with this option: -static

