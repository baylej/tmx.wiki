# Building dependencies on Windows

## LibXML2

This explain how to build LibXML2 to fit tmx's needs. It removes a lot of LibXML2's functionalities to make a lighter archive.

 1. Download [LibXML2](ftp://xmlsoft.org/libxml2/)
 2. untar (use [7zip](http://7-zip.org/))
 3. Open a command prompt in the `win32` subdir

### nmake

    cscript configure.js trio=no ftp=no http=no html=no c14n=no catalog=no docb=no xpath=yes xptr=no xinclude=no iconv=no icu=no iso8859x=no zlib=no lzma=no debug=no xml_debug=no mem_debug=no run_debug=no schemas=no schematron=no regexps=no modules=no tree=yes reader=yes writer=yes walker=no pattern=no push=yes valid=no sax1=no legacy=no output=yes python=no
    nmake /F Makefile.msvc

### mingw

    cscript configure.js trio=no ftp=no http=no html=no c14n=no catalog=no docb=no xpath=yes xptr=no xinclude=no iconv=no icu=no iso8859x=no zlib=no lzma=no debug=no xml_debug=no mem_debug=no run_debug=no schemas=no schematron=no regexps=no modules=no tree=yes reader=yes writer=yes walker=no pattern=no push=yes valid=no sax1=no legacy=no output=yes python=no compiler=mingw
    make -f Makefile.mingw

### Advanced
Add `debug=yes` to add debugging symbols.  
Add `cruntime=/MT` to link statically (msvc only)