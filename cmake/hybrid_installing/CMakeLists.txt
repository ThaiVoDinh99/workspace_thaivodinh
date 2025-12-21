cmake_minimum_required(VERSION 3.15)
project(hybrid_installing)
set(CMAKE_INSTALL_PREFIX ${CMAKE_BINARY_DIR})
add_subdirectory(apps)
add_executable(${PROJECT_NAME} main.cpp)
install(TARGETS ${PROJECT_NAME}
    RUNTIME
        DESTINATION "apps/Home"
)