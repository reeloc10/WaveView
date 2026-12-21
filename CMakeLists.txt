# SPDX-License-Identifier: Apache-2.0
# Copyright 2026 reeloc10

cmake_minimum_required(VERSION 3.20)
project(WaveView NONE)

find_package(Java REQUIRED COMPONENTS Development Runtime)

set(SRC_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/src/main/java")
set(RESOURCES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src/main/resources")
set(CLASSES_DIR "${CMAKE_BINARY_DIR}/classes")

file(GLOB_RECURSE WAVEVIEW_SOURCES CONFIGURE_DEPENDS
    "${SRC_ROOT}/waveview/*.java"
)

file(GLOB WAVEVIEW_PNGS CONFIGURE_DEPENDS
    "${RESOURCES_DIR}/*.png"
)

set(COPIED_PNGS "")
foreach(PNG_PATH IN LISTS WAVEVIEW_PNGS)
    get_filename_component(PNG_NAME "${PNG_PATH}" NAME)
    list(APPEND COPIED_PNGS "${CLASSES_DIR}/${PNG_NAME}")
endforeach()

set(BUILD_COMMANDS
    COMMAND "${CMAKE_COMMAND}" -E make_directory "${CLASSES_DIR}"
)

foreach(PNG_PATH IN LISTS WAVEVIEW_PNGS)
    get_filename_component(PNG_NAME "${PNG_PATH}" NAME)
    list(APPEND BUILD_COMMANDS
        COMMAND "${CMAKE_COMMAND}" -E copy_if_different
            "${PNG_PATH}"
            "${CLASSES_DIR}/${PNG_NAME}"
    )
endforeach()

list(APPEND BUILD_COMMANDS
    COMMAND "${Java_JAVAC_EXECUTABLE}"
        -Xlint:unchecked
        -Xlint:deprecation
        -sourcepath "${SRC_ROOT}"
        -d "${CLASSES_DIR}"
        ${WAVEVIEW_SOURCES}
)

add_custom_target(build ALL
    ${BUILD_COMMANDS}
    BYPRODUCTS ${COPIED_PNGS}
    COMMENT "Copying PNG resources and compiling WaveView Java sources"
    VERBATIM
)

add_custom_target(run
    COMMAND "${Java_JAVA_EXECUTABLE}" -cp "${CLASSES_DIR}" waveview.MainWindow
    DEPENDS build
    COMMENT "Running WaveView"
    USES_TERMINAL
    VERBATIM
)
