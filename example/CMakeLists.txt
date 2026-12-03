#----------------------------------------------------------------------------------------------------------------------
#
#----------------------------------------------------------------------------------------------------------------------
cmake_minimum_required(VERSION 3.31)

if(DEFINED ENV{CUDA_PATH})
    set(CMAKE_CUDA_COMPILER "$ENV{CUDA_PATH}/bin/nvcc.exe")
    set(CMAKE_CUDA_FLAGS_INIT "${CMAKE_CUDA_FLAGS_INIT} -allow-unsupported-compiler")
endif()

project(WindowsToolchainExample)

# Write properties that are influenced by the toolchain
#
message(STATUS "CMAKE_CROSSCOMPILING = ${CMAKE_CROSSCOMPILING}")
message(STATUS "CMAKE_SYSTEM_NAME = ${CMAKE_SYSTEM_NAME}")
message(STATUS "CMAKE_SYSTEM_PROCESSOR = ${CMAKE_SYSTEM_PROCESSOR}")
message(STATUS "MSVC_TOOLSET_VERSION = ${MSVC_TOOLSET_VERSION}")
message(STATUS "MSVC_VERSION = ${MSVC_VERSION}")

# Demonstrate that toolchain-related tooling can be found
#
find_program(NMAKE_PATH
    nmake.exe
)

message(STATUS "NMAKE_PATH = ${NMAKE_PATH}")

# Build a set of representative projects
#
add_compile_definitions(
    UNICODE
    _UNICODE
)

add_subdirectory(CommandLine)
add_subdirectory(CommandLineAsm)
add_subdirectory(CommandLineC)
add_subdirectory(SharedLibrary)
add_subdirectory(WindowsApplication)

if((CMAKE_CXX_COMPILER_ID STREQUAL "MSVC") AND (CMAKE_SYSTEM_PROCESSOR STREQUAL AMD64) AND (NOT EWDK))
    if(NOT (DEFINED ENV{CUDA_PATH}))
        message(WARNING "NVIDIA Cuda Toolkit not found - please make sure that the 'CUDA_PATH' environment variable is set.")
    else()
        add_subdirectory(CommandLineCuda)
    endif()
endif()

# 'import std' is only supported by some generators (e.g. not FASTBuild); CMake reports why when it is unavailable.
#
if((CMAKE_VERSION VERSION_GREATER_EQUAL 4.5.0) AND (CMAKE_CXX_COMPILER_IMPORT_STD_ERROR_MESSAGE STREQUAL ""))

    # clang-22 appears to have problems with the 'import std' feature, so we disable it for that compiler for now.
    if(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
        add_subdirectory(CommandLineModule)
    endif()
endif()
