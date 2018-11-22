Commands to correctly build https://github.com/ggreer/the_silver_searcher
```
yum -y groupinstall "Development Tools"
yum -y install pcre-devel xz-devel zlib-devel clang
git clone https://github.com/ggreer/the_silver_searcher.git
cd the_silver_searcher
./build.sh
```