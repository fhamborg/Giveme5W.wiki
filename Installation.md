# Mac OSX (10.12.3 Sierra)
```
brew install python3.6
```
install xcode via appstore, then start it to accept the license, then close it again

- git clone git@github.com:BLLIP/bllip-parser.git
- cd bllip-parser
- FOPENMP=-liomp5 make (according to https://github.com/BLLIP/bllip-parser/issues/19#issuecomment-237095263)
- brew install swig
- python3 setup.py install (this aborts)
- FOPENMP=-liomp5 /usr/bin/clang -fno-strict-aliasing -Wsign-compare -fno-common -dynamic -DNDEBUG -g -fwrapv -O3 -Wall -Wstrict-prototypes -arch i386 -arch x86_64 -g -I/Library/Frameworks/Python.framework/Versions/3.6/include/python3.6m -c second-stage/programs/features/simple-api.cc -o build/temp.macosx-10.6-intel-3.6/second-stage/programs/features/simple-api.o -iquote second-stage/programs/features/ -DSWIGFIX -std=c++11
- python3 setup.py install