cmake_minimum_required(VERSION 3.15)
project(FaroDocs)

include(${CMAKE_CURRENT_LIST_DIR}/../CMake/ProjectVersion.cmake)

message("Engine version: ${FaroEngineVersionFull}")

file(GLOB_RECURSE MarkdownFiles "${CMAKE_CURRENT_LIST_DIR}/*.md")

set(RelativeMarkdownFiles "")
foreach(X IN LISTS MarkdownFiles)
    file(RELATIVE_PATH RelFile "${CMAKE_CURRENT_LIST_DIR}" "${X}")
    string(APPEND RelativeMarkdownFiles "INPUT += ${RelFile}\n")

    message("Markdown file: ${RelFile}")
endforeach()

set(MarkdownFiles "${RelativeMarkdownFiles}")

configure_file(${CMAKE_CURRENT_LIST_DIR}/Doxygen.in ${CMAKE_CURRENT_LIST_DIR}/Doxygen @ONLY)
