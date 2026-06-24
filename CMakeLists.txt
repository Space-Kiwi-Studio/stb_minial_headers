cmake_minimum_required(VERSION 3.15)
project(stb LANGUAGES CXX)

add_library(stb STATIC
        ${CMAKE_CURRENT_SOURCE_DIR}/src/stb_image.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/src/stb_truetype.cpp
)

target_include_directories(stb PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_features(stb PUBLIC cxx_std_17)