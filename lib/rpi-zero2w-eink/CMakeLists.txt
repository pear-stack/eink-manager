cmake_minimum_required(VERSION 3.10)
project(rpi-zero2w-eink C)

set(CMAKE_SYSROOT ${CMAKE_SOURCE_DIR}/sysroot)
set(GPIOD_LIB ${CMAKE_SYSROOT}/usr/lib/aarch64-linux-gnu/libgpiod.so)
add_definitions(-DUSE_DEV_LIB -DRPI -DUSE_LGPIO_LIB)
add_compile_options(-w)

file(GLOB_RECURSE SOURCES
    "Config/*.c"
    "e-Paper/*.c"
    "Fonts/*.c"
    "GUI/*.c"
)

add_library(${PROJECT_NAME} STATIC ${SOURCES})

target_include_directories(${PROJECT_NAME} PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/Config
    ${CMAKE_CURRENT_SOURCE_DIR}/e-Paper
    ${CMAKE_CURRENT_SOURCE_DIR}/Fonts
    ${CMAKE_CURRENT_SOURCE_DIR}/GUI
    ${CMAKE_SYSROOT}/usr/include/lgpio
)

target_link_libraries(${PROJECT_NAME} PUBLIC ${GPIOD_LIB})

