cmake_minimum_required(VERSION 4.0)

set(TARGET_NAME rkDevelopTool)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_COLOR_DIAGNOSTICS ON)
set(CMAKE_CXX_STANDARD 17)

project(${TARGET_NAME})

add_executable(${PROJECT_NAME})

file(GLOB SOURCE_FILES "${CMAKE_CURRENT_SOURCE_DIR}/*.cpp")
file(GLOB HEADER_FILES "${CMAKE_CURRENT_SOURCE_DIR}/*.h")

target_sources(${TARGET_NAME} PRIVATE ${SOURCE_FILES} ${HEADER_FILES})

include_directories(
        ${CMAKE_CURRENT_BINARY_DIR}
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${PROJECT_SOURCE_DIR}/libusb/include/
)

set(Os_Build_Options
        $<$<COMPILE_LANGUAGE:CXX>: -Wno-pmf-conversions>
        -Wl,--gc-sections
        -fdata-sections
        -ffunction-sections
        -flto
)

target_compile_options(${TARGET_NAME} PRIVATE ${Os_Build_Options})
target_link_options(${TARGET_NAME} PRIVATE ${Os_Build_Options})

if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(${TARGET_NAME} PRIVATE -O0 -g)
    target_link_options(${TARGET_NAME} PRIVATE -O0 -g)
    target_compile_definitions(${TARGET_NAME} PRIVATE DEBUG)
else ()
    target_compile_options(${TARGET_NAME} PRIVATE -Os)
    target_link_options(${TARGET_NAME} PRIVATE -Os -Wl,--strip-all)
endif ()

if (TRUE)
    set(CMAKE_C_COMPILER i686-w64-mingw32-gcc)
    set(CMAKE_CXX_COMPILER i686-w64-mingw32-g++)
    set(CMAKE_OBJCOPY i686-w64-mingw32-objcopy)
    set(CMAKE_OBJDUMP i686-w64-mingw32-objdump)

    set(CMAKE_C_COMPILER_WORKS 1)
    set(CMAKE_CXX_COMPILER_WORKS 1)

    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -m32")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -m32")

    set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
    set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
endif ()

if (TRUE)
    target_link_libraries(${TARGET_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/libusb/MinGW32/static/libusb-1.0.a)
else ()
    target_link_libraries(${TARGET_NAME} PRIVATE usb-1.0)
endif ()

if (TRUE)
    target_link_options(${TARGET_NAME} PRIVATE -static -static-libgcc -static-libstdc++)
endif ()
