> Another work in progress.

## Set the C compiler for mulle-bootstrap and mulle-build

```
echo "mulle-clang" > .CC
echo "mulle-clang" > .CXX
```


## Get the Foundation via mulle-bootstrap

```
mulle-bootstrap init -n 
mulle-bootstrap setting repositories https://github.com/mulle-objc/MulleFoundation
mulle-bootstrap
```

## Create own project 

```
mkdir src
cat <<EOF > src/a.m
#import <Foundation/Foundation>

main()
{
   NSLog( @"hello");
}
EOF
```

## Create CMakeLists.txt

```
cat <<EOF > CMakeList.txt
...
cmake_minimum_required (VERSION 3.0)

project (a)

find_library( FOUNDATION_LIBRARY   NAMES Foundation)

add_executable( a
src/a.m
)

target_link_libraries( a
${FOUNDATION_LIBRARY}
)

install( TARGETS a DESTINATION "bin")

...
EOF
```

## Get mulle-configuration to make things a bit easier

```
mulle-bootstrap setting embedded_repositories https://github.com/mulle-objc/mulle-configuration
mulle-bootstrap

cat <<EOF > CMakeList.txt
...
set( CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${CMAKE_SOURCE_DIR}/mulle-configuration)

set( MULLE_LANGUAGE "ObjC")
if( "${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
  include( Debug)
else()
  include( Release)
endif()
...
EOF
```

## Use mulle-build to create your program

```
mulle-build
```




