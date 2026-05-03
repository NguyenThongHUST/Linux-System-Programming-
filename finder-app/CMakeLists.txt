cmake_minimum_required(VERSION 3.10)

project(Assigment02)

set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(TOOLCHAIN_PATH "/opt/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu")

set(CMAKE_C_COMPILER ${TOOLCHAIN_PATH}/bin/aarch64-none-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PATH}/bin/aarch64-none-linux-gnu-g++)

add_executable(assigment02 writer.c)