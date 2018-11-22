# Warning log when run `./build.sh`
```
checking for clang-format... no
configure: WARNING: clang-format not found. 'make test' will not detect improperly-formatted files.
checking that generated files are newer than configure... done
```

# Countermeasure
Install `clang`
```
yum -y install clang
```