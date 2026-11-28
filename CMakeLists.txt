
cmake_minimum_required(VERSION 3.16)

project(Analytical_Employee_Management
    VERSION 1.0.0
    DESCRIPTION "Employee data analysis and management system"
    LANGUAGES CXX
)

# Use C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Build configuration
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Source files
set(SOURCES
    src/main.cpp
    src/employee.cpp
    src/analytics.cpp
)

# Header files
set(HEADERS
    include/employee.h
    include/analytics.h
)

# Create executable
add_executable(Analytical_Employee_Management
    ${SOURCES}
    ${HEADERS}
)

# Include directories
target_include_directories(Analytical_Employee_Management
    PRIVATE
        ${PROJECT_SOURCE_DIR}/include
)

# Compiler warnings
if(MSVC)
    target_compile_options(Analytical_Employee_Management PRIVATE /W4)
else()
    target_compile_options(Analytical_Employee_Management PRIVATE
        -Wall
        -Wextra
        -Wpedantic
    )
endif()
