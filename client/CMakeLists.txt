# iRSDK Client Library
project(irsdk_client)

set(CLIENT_SOURCES
    irsdk_client.cpp
    irsdk_diskclient.cpp
)

set(CLIENT_HEADERS
    irsdk_client.h
    irsdk_defines.h
    irsdk_diskclient.h
)

# Create client library
add_library(irsdk_client ${CLIENT_SOURCES} ${CLIENT_HEADERS})

# Set target properties
set_target_properties(irsdk_client PROPERTIES
    PUBLIC_HEADER "${CLIENT_HEADERS}"
    FOLDER "Libraries"
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
)

# Create alias for consistent usage
add_library(iRSDK::irsdk_client ALIAS irsdk_client)

# Include directories
target_include_directories(irsdk_client
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../utils>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/irsdk>
)

# Link with utilities and Windows libraries
target_link_libraries(irsdk_client
    PUBLIC
        irsdk_utils
)

# Windows specific dependencies
if(WIN32)
    target_link_libraries(irsdk_client
        PUBLIC
            ws2_32
    )
endif()

# Installation
install(
    TARGETS irsdk_client
    EXPORT iRSDKTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/irsdk
)
