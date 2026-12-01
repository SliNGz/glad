cmake_minimum_required(VERSION 3.14)

project(glad)

# Modules
include(FetchContent)
FetchContent_Declare(cmake-tools
					 GIT_REPOSITORY git@github.com:SliNGz/cmake-tools.git
					 GIT_TAG main)
FetchContent_MakeAvailable(cmake-tools)
list(APPEND CMAKE_MODULE_PATH ${cmake-tools_SOURCE_DIR}/cmake)
include(Dependencies)
include(Flags)

# Sources
file(GLOB_RECURSE SOURCES
	 "include/*.h"
	 "src/*.c")

# Target
add_library(${PROJECT_NAME} STATIC ${SOURCES})

# Flags
target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_20)
cmake_tools_target_flags(${PROJECT_NAME})

# Binaries output directory
set(OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin/${CMAKE_SYSTEM_NAME}/${CMAKE_BUILD_TYPE})
set_target_properties(${PROJECT_NAME} PROPERTIES
					  ARCHIVE_OUTPUT_DIRECTORY ${OUTPUT_DIRECTORY}
					  LIBRARY_OUTPUT_DIRECTORY ${OUTPUT_DIRECTORY}
					  RUNTIME_OUTPUT_DIRECTORY ${OUTPUT_DIRECTORY})

# Include directories
target_include_directories(${PROJECT_NAME} PUBLIC
						   ${CMAKE_CURRENT_SOURCE_DIR}/include)

# Dependencies
set(FETCHCONTENT_QUIET OFF)
cmake_tools_target_dependencies(${PROJECT_NAME})