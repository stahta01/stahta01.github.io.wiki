# Problem 1
## Error
### gcc/../libcpp/include/line-map.h: No such file or directory
## Partial Command
### build/gengtype.exe -I gtyp-input.list -w tmp-gtype.state
## Confirmed Fix
### Fix is using relative instead of absolute path in GCC configure command
## See also [MinGW issue 1563](https://sourceforge.net/p/mingw/bugs/1563/)

# Problem 2
### Problem details
#### Happened during build of target-libgcc
#### The make command was "make all"
## Error
### checking for suffix of object files... configure: error:
### configure: error: cannot compute suffix of object files: cannot compile
## See also [GCC FAQ configure_suffix](https://gcc.gnu.org/wiki/FAQ#configure_suffix)
## Work around; this is not likely the correct solution
### Add next line before "make all" command
`export PATH=${srcdir}/build-${_build_suffix}/gcc:${PATH}`
#### Where ${srcdir}/build-${_build_suffix} is the GCC build folder used