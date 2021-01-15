简单带参数编译
g++ -o test test.cpp -lpthread

需要用C++11
g++ -o test test.cpp -std=c++11 -lpthread

需要带上其它动态库，只需要包含它的头文件
例如
#include "xxx.h"

在编译时加上xxx的so
g++ -o test test.cpp -lxxx



