cmake_minimum_required(VERSION 3.20)

if (NOT DEFINED CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
  set(CMAKE_CXX_EXTENSIONS OFF)
endif()

project(
  HelloWorld
  VERSION 0.0.2
  DESCRIPTION ""
  LANGUAGES CXX C)

find_package(zstd CONFIG REQUIRED)
find_package(bsl REQUIRED)
find_package(rmqcpp REQUIRED)
find_package(fmt CONFIG REQUIRED)
find_package(spdlog CONFIG REQUIRED)

add_subdirectory(lib/rpi-zero2w-eink)
add_executable(HelloWorld source/helloworld.cpp)
target_link_libraries(HelloWorld PRIVATE zstd::libzstd fmt::fmt spdlog::spdlog rmqcpp::rmq bsl rpi-zero2w-eink)

option(BUILD_TESTING "Build the testing tree." ON)
if(BUILD_TESTING)
  enable_testing()
  add_subdirectory(test)
endif()
