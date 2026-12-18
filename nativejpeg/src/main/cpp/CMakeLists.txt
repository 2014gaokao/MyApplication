cmake_minimum_required(VERSION 3.10.2)

project("nativejpeg")

set(TURBOJPEG_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")

add_library(turbojpeg STATIC IMPORTED)

set_target_properties(turbojpeg PROPERTIES IMPORTED_LOCATION "${TURBOJPEG_ROOT}/libs/${ANDROID_ABI}/libturbojpeg.a"
        INTERFACE_INCLUDE_DIRECTORIES "${TURBOJPEG_ROOT}/include")

add_library(native-jpeg SHARED jpeg_jni.cpp)

#target_link_options(nativejpeg PRIVATE "-Wl, -z, max-page-sze=16384")

find_library(lib_log log)

target_link_libraries(native-jpeg
        turbojpeg
        ${lib_log})