cmake_minimum_required(VERSION 3.15)

project(iRSDK
    VERSION 1.19.0
    DESCRIPTION "iRacing SDK - Client, Server and Utilities"
    LANGUAGES CXX C
)

# Set C++ standard
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Options
option(BUILD_EXAMPLES "Build example applications" ON)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)

# Set default build type if not specified
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Release" "MinSizeRel" "RelWithDebInfo")
endif()

# Output directories
# For single-config generators (Make, Ninja)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

# For multi-config generators (Visual Studio, Xcode)
foreach(CONFIG ${CMAKE_CONFIGURATION_TYPES})
    string(TOUPPER ${CONFIG} CONFIG_UPPER)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY_${CONFIG_UPPER} ${CMAKE_BINARY_DIR}/bin/${CONFIG})
    set(CMAKE_LIBRARY_OUTPUT_DIRECTORY_${CONFIG_UPPER} ${CMAKE_BINARY_DIR}/lib/${CONFIG})
    set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY_${CONFIG_UPPER} ${CMAKE_BINARY_DIR}/lib/${CONFIG})
endforeach()

# Use folders for IDE organization
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# Platform specific settings
if(WIN32)
    add_compile_definitions(
        WIN32
        _CONSOLE
        _CRT_SECURE_NO_WARNINGS
    )
    
    # Set minimum Windows version (Windows 7 for better compatibility)
    add_compile_definitions(WINVER=0x0601 _WIN32_WINNT=0x0601)
    
    # MSVC specific flags
    if(MSVC)
        # Warning level 4 for better code quality
        add_compile_options(/W4)
        # Disable specific warnings that are too noisy
        add_compile_options(/wd4100)  # Unreferenced formal parameter
        add_compile_options(/wd4127)  # Conditional expression is constant
        add_compile_options(/wd4996)  # Deprecated functions
        # Multi-processor compilation
        add_compile_options(/MP)
        # Use multibyte character set
        add_compile_options(/D_MBCS)
        # Enable function-level linking
        add_compile_options(/Gy)
        # Optimization flags for Release
        add_compile_options($<$<CONFIG:Release>:/O2 /Ob2 /Oi /Ot>)
        # Enable intrinsic functions
        add_compile_options($<$<CONFIG:Release>:/Oi>)
    endif()
else()
    # GCC/Clang specific flags
    if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
        add_compile_options(-Wall -Wextra -Wpedantic)
        # Disable specific warnings
        add_compile_options(-Wno-unused-parameter)
        # Optimization flags for Release
        add_compile_options($<$<CONFIG:Release>:-O3>)
    endif()
endif()

# Position Independent Code for shared libraries
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# RPATH settings for better portability
if(UNIX)
    set(CMAKE_INSTALL_RPATH "$ORIGIN/../lib")
    set(CMAKE_BUILD_RPATH "${CMAKE_BINARY_DIR}/lib")
    set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

# Include general directories
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# Add subdirectories
add_subdirectory(utils)
add_subdirectory(client)
add_subdirectory(server)

if(BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

# Installation rules
include(GNUInstallDirs)

# Install headers
install(
    FILES
        client/irsdk_client.h
        client/irsdk_defines.h
        client/irsdk_diskclient.h
        utils/yaml_parser.h
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/irsdk
)

# Create and install package config files
include(CMakePackageConfigHelpers)

# Check if config template exists
if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/cmake/iRSDKConfig.cmake.in")
    message(WARNING "iRSDKConfig.cmake.in not found, package config will not be generated")
else()
    write_basic_package_version_file(
        "${CMAKE_CURRENT_BINARY_DIR}/iRSDKConfigVersion.cmake"
        VERSION ${PROJECT_VERSION}
        COMPATIBILITY AnyNewerVersion
    )

    configure_package_config_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/cmake/iRSDKConfig.cmake.in"
        "${CMAKE_CURRENT_BINARY_DIR}/iRSDKConfig.cmake"
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iRSDK
    )

    install(
        FILES
            "${CMAKE_CURRENT_BINARY_DIR}/iRSDKConfig.cmake"
            "${CMAKE_CURRENT_BINARY_DIR}/iRSDKConfigVersion.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iRSDK
    )
endif()

# Export targets
install(
    EXPORT iRSDKTargets
    FILE iRSDKTargets.cmake
    NAMESPACE iRSDK::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iRSDK
)

# Print configuration summary
message(STATUS "")
message(STATUS "=== iRSDK Configuration Summary ===")
message(STATUS "Version: ${PROJECT_VERSION}")
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "Build examples: ${BUILD_EXAMPLES}")
message(STATUS "Build shared libs: ${BUILD_SHARED_LIBS}")
message(STATUS "Install prefix: ${CMAKE_INSTALL_PREFIX}")
message(STATUS "===================================")
message(STATUS "")
