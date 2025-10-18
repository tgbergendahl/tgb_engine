cmake_minimum_required(VERSION 3.10)

# Set OpenGL policy to use GLVND (modern approach)
if(POLICY CMP0072)
    cmake_policy(SET CMP0072 NEW)
endif()

project(new_project)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)

add_executable(new_project
    src/config.h
    src/main.cpp
    src/glad.c
)

target_include_directories(new_project PRIVATE dependencies)

target_link_libraries(new_project glfw OpenGL::GL)