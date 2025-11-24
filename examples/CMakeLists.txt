# iRSDK Examples
# All example projects are optional and can be excluded from the build

message(STATUS "Building examples...")

# Macro to create an example executable
# Usage: add_irsdk_example(<name> SOURCES <source_files> DEPENDENCIES <libraries>)
# Arguments:
#   name - Name of the example executable
#   SOURCES - List of source files for the example
#   DEPENDENCIES - List of iRSDK libraries to link against (e.g., irsdk_client, irsdk_utils)
#   EXTRA_LIBS - Optional additional libraries to link
macro(add_irsdk_example name)
    cmake_parse_arguments(ARG "" "" "SOURCES;DEPENDENCIES;EXTRA_LIBS" ${ARGN})
    
    add_executable(${name} ${ARG_SOURCES})
    
    # Set folder for IDE organization
    set_target_properties(${name} PROPERTIES
        FOLDER "Examples"
        OUTPUT_NAME ${name}
        VERSION ${PROJECT_VERSION}
    )
    
    # Link with required libraries (includes will be inherited)
    target_link_libraries(${name}
        PRIVATE
            ${ARG_DEPENDENCIES}
            ${ARG_EXTRA_LIBS}
    )
    
    # Windows specific settings
    if(WIN32)
        set_target_properties(${name} PROPERTIES
            WIN32_EXECUTABLE FALSE
        )
    endif()
    
    # Installation
    install(
        TARGETS ${name}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}/examples
    )
endmacro()

# Global option to build all examples
option(BUILD_ALL_EXAMPLES "Build all example applications" ON)

# Individual example options (only used if BUILD_ALL_EXAMPLES is OFF)
option(BUILD_EXAMPLE_READTEST "Build readtest example" ON)
option(BUILD_EXAMPLE_WRITETEST "Build writetest example" ON)
option(BUILD_EXAMPLE_MSGTEST "Build msgtest example" ON)
option(BUILD_EXAMPLE_CSV2IBT "Build csv2ibt example" ON)
option(BUILD_EXAMPLE_DUMPSETUP "Build dumpSetup example" ON)
option(BUILD_EXAMPLE_LAPTIMING "Build lapTiming example" ON)
option(BUILD_EXAMPLE_FFBFORCE "Build ffbforce example" ON)
option(BUILD_EXAMPLE_IR2AD "Build ir2ad example" ON)

# Helper macro to check if an example should be built
macro(should_build_example var)
    if(BUILD_ALL_EXAMPLES OR ${var})
        set(${var} ON)
    else()
        set(${var} OFF)
    endif()
endmacro()

# Apply the build logic to each example
should_build_example(BUILD_EXAMPLE_READTEST)
should_build_example(BUILD_EXAMPLE_WRITETEST)
should_build_example(BUILD_EXAMPLE_MSGTEST)
should_build_example(BUILD_EXAMPLE_CSV2IBT)
should_build_example(BUILD_EXAMPLE_DUMPSETUP)
should_build_example(BUILD_EXAMPLE_LAPTIMING)
should_build_example(BUILD_EXAMPLE_FFBFORCE)
should_build_example(BUILD_EXAMPLE_IR2AD)

# readtest - Basic telemetry reading example
if(BUILD_EXAMPLE_READTEST)
    add_irsdk_example(irsdk_readtest
        SOURCES readtest/readtest.cpp
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# writetest - Example of writing telemetry data
if(BUILD_EXAMPLE_WRITETEST)
    add_irsdk_example(irsdk_writetest
        SOURCES writetest/writetest.cpp
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# msgtest - Message/broadcast test
if(BUILD_EXAMPLE_MSGTEST)
    add_irsdk_example(irsdk_msgtest
        SOURCES msgtest/msgtest.cpp
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# csv2ibt - Convert CSV to IBT format
if(BUILD_EXAMPLE_CSV2IBT)
    add_irsdk_example(irsdk_csv2ibt
        SOURCES
            csv2ibt/csv2ibt.cpp
            csv2ibt/irsdk_csvclient.cpp
            csv2ibt/irsdk_csvclient.h
        DEPENDENCIES irsdk_utils
    )
endif()

# dumpSetup - Dump setup information
if(BUILD_EXAMPLE_DUMPSETUP)
    add_irsdk_example(irsdk_dumpSetup
        SOURCES dumpSetup/dumpSetup.cpp
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# lapTiming - Lap timing display
if(BUILD_EXAMPLE_LAPTIMING)
    add_irsdk_example(irsdk_lapTiming
        SOURCES
            lapTiming/lapTiming.cpp
            lapTiming/console.cpp
            lapTiming/console.h
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# ffbforce - Force feedback example
if(BUILD_EXAMPLE_FFBFORCE)
    add_irsdk_example(irsdk_ffbforce
        SOURCES ffbforce/ffbforce.cpp
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# ir2ad - iRacing to Arduino/Serial adapter
if(BUILD_EXAMPLE_IR2AD)
    add_irsdk_example(irsdk_ir2ad
        SOURCES
            ir2ad/ir2ad.cpp
            ir2ad/serial.cpp
            ir2ad/serial.h
        DEPENDENCIES irsdk_client irsdk_utils
    )
endif()

# Print which examples are being built
message(STATUS "")
message(STATUS "=== Examples Configuration ===")
message(STATUS "readtest:   ${BUILD_EXAMPLE_READTEST}")
message(STATUS "writetest:  ${BUILD_EXAMPLE_WRITETEST}")
message(STATUS "msgtest:    ${BUILD_EXAMPLE_MSGTEST}")
message(STATUS "csv2ibt:    ${BUILD_EXAMPLE_CSV2IBT}")
message(STATUS "dumpSetup:  ${BUILD_EXAMPLE_DUMPSETUP}")
message(STATUS "lapTiming:  ${BUILD_EXAMPLE_LAPTIMING}")
message(STATUS "ffbforce:   ${BUILD_EXAMPLE_FFBFORCE}")
message(STATUS "ir2ad:      ${BUILD_EXAMPLE_IR2AD}")
message(STATUS "==============================")
message(STATUS "")
