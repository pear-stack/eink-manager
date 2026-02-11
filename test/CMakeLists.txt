find_package(Catch2 3 CONFIG REQUIRED)

add_executable(UnitTests tests.cpp)

target_link_libraries(UnitTests PRIVATE Catch2::Catch2WithMain)

include(Catch)
catch_discover_tests(UnitTests)
