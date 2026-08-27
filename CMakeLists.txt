cmake_minimum_required(VERSION 3.18.1)
project("gdmultiplayer")

add_library(
    gdmultiplayer
    SHARED
    dllmain.cpp
    PlayLayer.cpp
)

find_library(log-lib log)

target_link_libraries(
    gdmultiplayer
    ${log-lib}
)
