> Another work in progress.

## Set the C compiler for mulle-bootstrap and mulle-build

```
echo "mulle-clang" > .CC
echo "MulleObjCOSFoundation" > .CXX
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
EOF
```

## Create CMakeLists.txt

```
```

## Get mulle-configuration to make a bit easier

```
mulle-bootstrap setting embedded_repositories https://github.com/mulle-objc/mulle-configuration
mulle-bootstrap
```

## Use mulle-build to create your program

```
mulle-build
```




