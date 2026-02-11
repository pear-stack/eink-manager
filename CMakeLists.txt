cmake_minimum_required(VERSION 3.20)

if (NOT DEFINED CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 20)
  set(CMAKE_CXX_EXTENSIONS OFF)
endif()

project(
  HelloWorld
  VERSION 0.0.2
  DESCRIPTION ""
  LANGUAGES CXX C)

find_package(zstd CONFIG REQUIRED)
find_package(rmqcpp REQUIRED)

add_executable(HelloWorld source/helloworld.cpp)
target_link_libraries(HelloWorld PRIVATE zstd::libzstd rmqcpp::rmq)

option(BUILD_TESTING "Build the testing tree." ON)
if(BUILD_TESTING)
  enable_testing()
  add_subdirectory(test)
endif()
