# Copyright 2018, 2019, 2026 Peter Dimov
# Distributed under the Boost Software License, Version 1.0.
# See accompanying file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt

cmake_minimum_required(VERSION 3.8...4.5)

project(boost_mp11 VERSION 1.93.0 LANGUAGES CXX)

add_library(boost_mp11 INTERFACE)
add_library(Boost::mp11 ALIAS boost_mp11)

target_include_directories(boost_mp11 INTERFACE include)
target_compile_features(boost_mp11 INTERFACE cxx_std_11)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)

  if(CMAKE_VERSION VERSION_LESS 3.14)
    message(FATAL_ERROR "Standalone build of mp11 requires CMake 3.14+")
  endif()

  # Fetch CMake support files

  include(FetchContent)

  find_package(Git REQUIRED)

  set(boost_git_tag "boost-${PROJECT_VERSION}")

  execute_process(
    COMMAND ${GIT_EXECUTABLE} ls-remote --exit-code "https://github.com/boostorg/boost" "${boost_git_tag}"
    RESULT_VARIABLE ls_remote_result OUTPUT_QUIET ERROR_QUIET)

  if(NOT ls_remote_result EQUAL 0)

    message(STATUS "'${boost_git_tag}' is not present in 'https://github.com/boostorg/boost', using 'develop'")
    set(boost_git_tag "develop")

  endif()

  FetchContent_Declare(boostorg_cmake QUIET GIT_REPOSITORY "https://github.com/boostorg/cmake" GIT_TAG ${boost_git_tag} GIT_SHALLOW 1)
  FetchContent_MakeAvailable(boostorg_cmake)

  list(APPEND CMAKE_MODULE_PATH ${boostorg_cmake_SOURCE_DIR}/include)

  # Testing (off by default)

  option(BUILD_TESTING "Build the tests." OFF)
  include(CTest)

  FetchContent_Declare(boostorg_assert QUIET GIT_REPOSITORY "https://github.com/boostorg/assert" GIT_TAG ${boost_git_tag} GIT_SHALLOW 1)
  FetchContent_Declare(boostorg_config QUIET GIT_REPOSITORY "https://github.com/boostorg/config" GIT_TAG ${boost_git_tag} GIT_SHALLOW 1)
  FetchContent_Declare(boostorg_core QUIET GIT_REPOSITORY "https://github.com/boostorg/core" GIT_TAG ${boost_git_tag} GIT_SHALLOW 1)
  FetchContent_Declare(boostorg_throw_exception QUIET GIT_REPOSITORY "https://github.com/boostorg/throw_exception" GIT_TAG ${boost_git_tag} GIT_SHALLOW 1)

  if(BUILD_TESTING)

    set(BUILD_TESTING OFF) # hide cache variable

    FetchContent_MakeAvailable(boostorg_assert boostorg_config boostorg_core boostorg_throw_exception)

    unset(BUILD_TESTING)

  endif()

  # Do not use the default BoostInstall versioned layout on Windows when standalone
  set(BOOST_INSTALL_LAYOUT "system" CACHE STRING "Installation layout (versioned, tagged, or system)")

  include(BoostInstall)

  boost_install(TARGETS boost_mp11 HEADER_DIRECTORY include/)

endif()

if(BUILD_TESTING)

  add_subdirectory(test)

endif()
