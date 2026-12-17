cmake_minimum_required(VERSION 3.16)
project(vaja1)

set(CMAKE_CXX_STANDARD 20)

add_executable(vaja1 src/main.cpp
        src/ArithmeticCoder.cpp
        src/ArithmeticCoder.h
        src/BitWriter.h
        src/BitReader.h)
