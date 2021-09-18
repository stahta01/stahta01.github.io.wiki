# Problem 1
## Error
### gcc/../libcpp/include/line-map.h: No such file or directory
## Partial Command
### build/gengtype.exe -I gtyp-input.list -w tmp-gtype.state
## Confirmed Fix
### Fix is using relative instead of absolute path in GCC configure command
## See also
### [MinGW issue 1563](https://sourceforge.net/p/mingw/bugs/1563/)

# Problem 2
## Error
### checking for suffix of object files... configure: error:
### configure: error: cannot compute suffix of object files: cannot compile
### See `config.log' for more details
### make[1]: *** [Makefile:13005: configure-target-libgcc] Error 1

## Possible Multipart solution if the problem was "cc1" was not in the path

### Add the location the cc1 file installation to an exported path
#### Replace <prefix> with installation prefix
#### Replace <version> with compiler version; example 10.3.0
`export PATH="<prefix>/lib/gcc/x86_64-w64-mingw32/<version>:$PATH"`
### Add the "make all-gcc" and "make install-gcc" this installs cc1 to the path exported
`make all-gcc && 
make install-gcc
`
### The two commands below are likely what was already being done
`make all && 
make install
`
