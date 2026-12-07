cmake_minimum_required(VERSION 3.25)

if(POLICY CMP0177)
    # Policy CMP0177: install() DESTINATION paths are normalized
    # Introduced in CMake 3.31
    cmake_policy(SET CMP0177 NEW)
endif()

list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake)
include(identity)

project(${PROJECT_NAME} VERSION ${PROJECT_VERSION} LANGUAGES C CXX)

if(ANDROID)
    set(BUILD_SERVER OFF CACHE BOOL "" FORCE)
    set(BUILD_CLIENT ON CACHE BOOL "" FORCE)
    set(BUILD_RENDERER_GL1 ON CACHE BOOL "" FORCE)
    set(BUILD_RENDERER_GL2 OFF CACHE BOOL "" FORCE)
    set(BUILD_GAME_LIBRARIES ON CACHE BOOL "" FORCE)
    set(BUILD_GAME_QVMS OFF CACHE BOOL "" FORCE)
    set(USE_RENDERER_DLOPEN OFF CACHE BOOL "" FORCE)
    set(USE_OPENAL ON CACHE BOOL "" FORCE)
    set(USE_OPENAL_DLOPEN OFF CACHE BOOL "" FORCE)
    set(USE_HTTP OFF CACHE BOOL "" FORCE)
    set(USE_VOIP OFF CACHE BOOL "" FORCE)
    set(USE_MUMBLE OFF CACHE BOOL "" FORCE)
    set(USE_FREETYPE OFF CACHE BOOL "" FORCE)
    add_compile_definitions(
        NET_NOUDP=1
        NET_NOIPX=1
        SDL_MAIN_HANDLED
    )
else()
    option(BUILD_SERVER "Build dedicated server" ON)
    option(BUILD_CLIENT "Build client" ON)
    option(BUILD_RENDERER_GL1 "Build GL1 renderer" ON)
    option(BUILD_RENDERER_GL2 "Build GL2 renderer" OFF)
    option(BUILD_GAME_LIBRARIES "Build game module libraries" ON)
    option(BUILD_GAME_QVMS "Build game module qvms" ON)
    option(USE_RENDERER_DLOPEN "Dynamically load the renderer(s)" ON)
    option(USE_OPENAL "OpenAL audio" ON)
    option(USE_OPENAL_DLOPEN "Dynamically load OpenAL" ON)
    option(USE_HTTP "HTTP download support" ON)
    option(USE_VOIP "Voice chat" OFF)
    option(USE_MUMBLE "Mumble support" OFF)
    option(USE_FREETYPE "Freetype font rendering" OFF)
endif()

option(BUILD_STANDALONE "Build binaries for standalone games" OFF)
option(USE_CODEC_VORBIS "Ogg Vorbis support" ON)
option(USE_CODEC_OPUS "Ogg Opus support" ON)
option(USE_CODEC_MAD "MP3 support" ON)

option(USE_INTERNAL_LIBS "Use internally packaged libraries" ON)
option(USE_INTERNAL_SDL "Use internal SDL binary (if available)" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_ZLIB "Use internal copy of zlib" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_JPEG "Use internal copy of libjpeg" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_OGG "Use internal copy of ogg" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_VORBIS "Use internal copy of vorbis" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_OPUS "Use internal copy of opus" ${USE_INTERNAL_LIBS})
option(USE_INTERNAL_MAD "Use internal copy of libmad" ${USE_INTERNAL_LIBS})

# Release build by default, set externally if you want something else
if(NOT CMAKE_CONFIGURATION_TYPES AND NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

# Disable LTO on Android NDK to avoid archive/lld symbol issues across mixed C/C++ targets
if(NOT ANDROID)
    include(CheckIPOSupported)
    check_ipo_supported(RESULT IPO_SUPPORTED)
    if(IPO_SUPPORTED)
        set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
        set(CMAKE_INTERPROCEDURAL_OPTIMIZATION_DEBUG FALSE)
    endif()
endif()

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT ANDROID)
    set(CMAKE_SHARED_LIBRARY_PREFIX "")
endif()

set(SOURCE_DIR ${CMAKE_SOURCE_DIR}/code)

# Enable unit testing
if(NOT ANDROID)
    include(CTest)
endif()

if(DEFINED ENV{SOURCE_DATE_EPOCH})
    string(TIMESTAMP PRODUCT_DATE "%b %d %Y" UTC)
    add_compile_definitions(PRODUCT_DATE="${PRODUCT_DATE}")
endif()

include(compilers/all)
include(platforms/all)
include(libraries/all)
include(deploy/all)

include(version)

include(server)
include(renderer_gl1)
include(renderer_gl2)
include(client)
include(basegame)
#include(missionpack)
include(launcher)

include(post_configure)
#include(installer)

if(ANDROID)
    find_package(SDL2 REQUIRED CONFIG)

    set(_moh_entry_src "${CMAKE_SOURCE_DIR}/build/android/android_sdl_entry.c")
    if(NOT EXISTS "${_moh_entry_src}")
        set(_moh_entry_src "${CMAKE_CURRENT_BINARY_DIR}/android_main_entry.c")
        file(WRITE "${_moh_entry_src}" [[
#if defined(__ANDROID__)
#define SDL_MAIN_HANDLED
#include "SDL.h"
#include <jni.h>
#include <android/log.h>

#ifdef main
#undef main
#endif

#ifdef __cplusplus
extern "C" {
#endif

extern int SDL_main(int argc, char *argv[]) __attribute__((weak));

__attribute__((weak))
int main(int argc, char **argv) {
    if (SDL_main) {
        return SDL_main(argc, argv);
    }
    __android_log_print(ANDROID_LOG_WARN, "OpenMoHAA", "SDL_main symbol not found");
    return 0;
}

JNIEXPORT void JNICALL
Java_org_libsdl_app_SDLActivity_nativeInit(JNIEnv* env, jclass cls, jobject obj) {
    (void)env;
    (void)cls;
    (void)obj;
}

#ifdef __cplusplus
}
#endif
#endif
]])
    endif()

    if(NOT TARGET main)
        add_library(main SHARED "${_moh_entry_src}")
        set_target_properties(main PROPERTIES PREFIX "lib")
        target_compile_definitions(main PRIVATE SDL_MAIN_HANDLED)
        target_link_libraries(main PRIVATE SDL2::SDL2 log)
        if(DEFINED SYSROOT_DIR AND EXISTS "${SYSROOT_DIR}/arm64-v8a/lib/libopenal.a")
            target_link_libraries(main PRIVATE "${SYSROOT_DIR}/arm64-v8a/lib/libopenal.a" OpenSLES)
        endif()
    endif()
endif()
