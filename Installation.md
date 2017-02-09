# Mac OSX (10.12.3 Sierra)
```
brew install python3.6
```
install xcode via appstore, then start it to accept the license, then close it again

- git clone git@github.com:BLLIP/bllip-parser.git
- cd bllip-parser
- FOPENMP=-liomp5 make (according to https://github.com/BLLIP/bllip-parser/issues/19#issuecomment-237095263)
- brew install swig
- python3 setup.py install