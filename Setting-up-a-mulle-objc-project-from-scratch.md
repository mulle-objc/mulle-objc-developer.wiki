> Another work in progress. This will work when MulleFoundation gets released

If `mulle-objc-init` is available, just run this. It will do the following things for you automatically.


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

sed -i -e '/^project/r mulle-configuration/MulleObjC.cmake.snippet' CMakeLists.txt
```

## Use mulle-build to create your program

```
echo "mulle-clang" > .CC
echo "mulle-clang" > .CXX
mulle-build
```




