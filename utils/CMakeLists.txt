# iRSDK Utilities Library
project(irsdk_utils)

set(UTILS_SOURCES
    irsdk_utils.cpp
    yaml_parser.cpp
)

set(UTILS_HEADERS
    yaml_parser.h
)

# Create utility library
add_library(irsdk_utils ${UTILS_SOURCES} ${UTILS_HEADERS})

# Set target properties
set_target_properties(irsdk_utils PROPERTIES
    PUBLIC_HEADER "${UTILS_HEADERS}"
    FOLDER "Libraries"
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
)

# Create alias for consistent usage
add_library(iRSDK::irsdk_utils ALIAS irsdk_utils)

# Include directories
target_include_directories(irsdk_utils
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../client>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/irsdk>
)

# Installation
install(
    TARGETS irsdk_utils
    EXPORT iRSDKTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/irsdk
)
