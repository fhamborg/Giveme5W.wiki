what i tried so far
```
brew install python3.6
pip3 install -r requirements.txt
```

gives an error during compiling

install xcode via appstore, then start it to accept the license, then close it again

didnt help

next:
- git clone git@github.com:BLLIP/bllip-parser.git
- cd bllip-parser
- FOPENMP=-liomp5 make (according to https://github.com/BLLIP/bllip-parser/issues/19#issuecomment-237095263)
- brew install swig
- python3 setup.py install