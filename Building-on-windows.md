#Building on windows

---

You need [cmake](http://cmake.org) to generate project files/makefile.  
Dependencies : [Zlib](http://zlib.net/), [Jansson](http://www.digip.org/jansson/) and [LibXml2](http://xmlsoft.org).  
Binaries for windows are available :
 * [MSVS 10](http://bayle.jonathan.free.fr/f/tmx0.8_deps-msvc10.zip) (MD)
 * [MinGW 4.6.2](http://bayle.jonathan.free.fr/f/tmx0.8_deps-mingw4_6_2.zip)

You can build TMX in a few steps :

1. Run **cmake-gui**
2. Set the path to the directory containing `CMakeList.txt`
3. Set the path to the build directory (this directory may not exist, cmake will make it)
4. Click on **Configure** and select a generator
5. You may need to set paths to dependencies and the install path
6. If you want to modify compilers flags, check the *Advanced* checkbox
7. Click on **Generate**

## MinGW

8. Browse to your build directory (step 3)
9. Perform a *Shift+RightClic* on the white background
10. Click on **Open command window here**
11. make
12. make install

## NMake

CMake needs nmake.exe in the PATH, so run the **Visual Studio Command Prompt**  
(Click Start → Programs → Microsoft Visual Studio → Visual Studio Tools → Visual Studio Command Prompt)

Run `cmake-gui` : type cmake-gui in the command prompt (cmake installer adds itself in windows PATH)

do step 1 → step 7

8. Use `cd` to browse to you build directory (step 3)
9. nmake
10. nmake install