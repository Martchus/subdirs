cmake_minimum_required(VERSION 3.17.0 FATAL_ERROR)

project("pianobooster-ng-subdirs")
set(SUBDIRS_PREFIX "../..")
enable_testing()

set(CMAKE_INSTALL_RPATH_USE_LINK_PATH true)

# configure needed features of c++utilities/qtutilities
option(USE_ICONV "enables use of iconv" OFF)
option(USE_NATIVE_FILE_BUFFER "enables use of native file buffer" OFF)
option(USE_PCRE2 "enables use of pcre2" OFF)
option(WIDGETS_GUI "enables Qt Widgets GUI" OFF)
option(QUICK_GUI "enables Qt Quick GUI" ON)

# do not use unity build by default (currently leads to compilation errors)
option(MUSE_COMPILE_USE_UNITY "Use unity build" OFF)

# prefer using system libraries
set(EXTDEPS_OVERRIDE_ALL "SYSTEM" CACHE STRING "Use system packages for external dependencies")

# set other options in-line with Arch Linux PKGBUILD
if (LINUX)
    option(CMAKE_POSITION_INDEPENDENT_CODE "" ON)
endif ()
option(MUE_INSTALL_SOUNDFONT "" ON)

message(STATUS "Adding c++utilities subdir")
add_subdirectory(${SUBDIRS_PREFIX}/c++utilities c++utilities)
set(c++utilities${CONFIGURATION_PACKAGE_SUFFIX}_DIR "${CMAKE_CURRENT_BINARY_DIR}/c++utilities")
list(APPEND CMAKE_MODULE_PATH ${CPP_UTILITIES_SOURCE_DIR}/cmake/modules)
link_directories(${CPP_UTILITIES_BINARY_DIR})

message(STATUS "Adding qtutilities subdir")
add_subdirectory(${SUBDIRS_PREFIX}/qtutilities qtutilities)
set(qtutilities${CONFIGURATION_PACKAGE_SUFFIX_QTUTILITIES}_DIR "${CMAKE_CURRENT_BINARY_DIR}/qtutilities")
list(APPEND CMAKE_MODULE_PATH ${QT_UTILITIES_SOURCE_DIR}/cmake/modules)
link_directories(${QT_UTILITIES_BINARY_DIR})

message(STATUS "Adding pianobooster-ng subdir")
add_subdirectory(${SUBDIRS_PREFIX}/pianobooster-ng pianobooster-ng)
