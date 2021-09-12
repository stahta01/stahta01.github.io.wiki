# Problem 1
## Error
### gcc/../libcpp/include/line-map.h: No such file or directory
## Partial Command
### build/gengtype.exe -I gtyp-input.list -w tmp-gtype.state
## Possible Fix
### Fix is using relative instead of absolute path in GCC configure command
## See also
### [MinGW issue 1563](https://sourceforge.net/p/mingw/bugs/1563/)