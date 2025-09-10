cmake_minimum_required(VERSION 3.10)

# 项目名称和语言
project(lib_book LANGUAGES C CXX)

# 设置目录
set(PRIVATE_INCLUDE_DIRS
    ./include/json
)
target_include_directories(lib_book
PRIVATE
    ${PRIVATE_INCLUDE_DIRS}
)

target_link_libraries(my_app ./lib/libjsoncpp.a)

# 添加可执行文件
add_executable(my_app main.cpp)