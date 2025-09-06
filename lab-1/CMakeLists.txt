cmake_minimum_required(VERSION 3.16)
project(operating-systems-1)

set(CMAKE_C_STANDARD 11)

add_executable(operating-systems-1 src/task-4.c)
install(TARGETS operating-systems-1 RUNTIME DESTINATION bin)