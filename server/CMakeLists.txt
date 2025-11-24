# iRSDK Server
project(irsdk_server)

set(SERVER_SOURCES
    main.cpp
    irsdk_server.cpp
    irsdk_memserver.cpp
    irsdk_diskserver.cpp
)

set(SERVER_HEADERS
    irsdk_server.h
    irsdk_memserver.h
    irsdk_diskserver.h
)

# Create server executable
add_executable(irsdk_server ${SERVER_SOURCES} ${SERVER_HEADERS})

# Set target properties
set_target_properties(irsdk_server PROPERTIES
    FOLDER "Server"
    OUTPUT_NAME "irsdk_server"
    VERSION ${PROJECT_VERSION}
)

# Link with required libraries
target_link_libraries(irsdk_server
    PRIVATE
        irsdk_client
        irsdk_utils
)

# Windows specific settings
if(WIN32)
    # Set console subsystem
    set_target_properties(irsdk_server PROPERTIES
        WIN32_EXECUTABLE FALSE
    )
    # Link Windows libraries
    target_link_libraries(irsdk_server
        PRIVATE
            ws2_32
    )
endif()

# Installation
install(
    TARGETS irsdk_server
    EXPORT iRSDKTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
