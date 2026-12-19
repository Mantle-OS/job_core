cmake_minimum_required(VERSION 3.25)

project(JobCore
    VERSION 0.0.1
    LANGUAGES CXX
)

option(BUILD_TESTS "Build Job Core and Friends Tests" ON)
option(BUILD_SHARED_LIBS "Build shared libraries" ON)

include(CheckCXXCompilerFlag)
include(CheckSourceCompiles)
include(GenerateExportHeader)
include(GNUInstallDirs)
include(CheckIPOSupported)
include(CMakePackageConfigHelpers)

check_ipo_supported(RESULT has_ipo OUTPUT output)
if(has_ipo)
    message(STATUS "IPO/LTO is supported: enabling")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
else()
    message(WARNING "IPO/LTO is not supported: ${output}")
endif()

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW) # timestamps
endif()

find_package(PkgConfig REQUIRED)




add_subdirectory(libs)

if(BUILD_TESTS)
    pkg_check_modules(CatchTwo REQUIRED catch2-with-main)
    enable_testing()
    add_subdirectory(tests)
endif()

add_subdirectory(docs)
