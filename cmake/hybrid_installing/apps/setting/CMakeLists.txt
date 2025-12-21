cmake_minimum_required(VERSION 3.15)
project(setting)

add_executable(${PROJECT_NAME} main.cpp)

install(TARGETS ${PROJECT_NAME}
    RUNTIME
        DESTINATION "apps/Setting"
)