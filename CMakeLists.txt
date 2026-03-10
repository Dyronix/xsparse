cmake_minimum_required(VERSION 3.20)

project(xsparse VERSION 0.1.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

option(XSPARSE_INSTALL "Enable install/export targets" ON)

file(GLOB XSPARSE_PUBLIC_HEADERS CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/include/*.h"
  "${CMAKE_CURRENT_SOURCE_DIR}/include/*.hpp"
)

if(NOT XSPARSE_PUBLIC_HEADERS)
  message(FATAL_ERROR "No public headers found in ${CMAKE_CURRENT_SOURCE_DIR}/include.")
endif()

add_library(xsparse INTERFACE)
add_library(xsparse::xsparse ALIAS xsparse)

target_compile_features(xsparse INTERFACE cxx_std_17)
target_include_directories(xsparse
  INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

if(XSPARSE_INSTALL)
  install(
    TARGETS xsparse
    EXPORT xsparseTargets
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
  )

  install(
    DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  )

  install(
    EXPORT xsparseTargets
    FILE xsparseTargets.cmake
    NAMESPACE xsparse::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/xsparse"
  )

  configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/xsparseConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/xsparseConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/xsparse"
  )

  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/xsparseConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
  )

  install(
    FILES
      "${CMAKE_CURRENT_BINARY_DIR}/xsparseConfig.cmake"
      "${CMAKE_CURRENT_BINARY_DIR}/xsparseConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/xsparse"
  )
endif()
