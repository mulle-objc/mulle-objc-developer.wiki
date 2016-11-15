Distribution     | Bitwidth | Method  | Comment
-----------------|----------|---------|-----------------
Ubuntu 16.04 LTS | 64       |linuxbrew| If **llvm** doesn't build, because it can't find a proper compiler, use `brew install gcc`. This may get you further but then more problems arise. The commandline that linuxbrew needs is `brew install llvm --with-libcxx`.
