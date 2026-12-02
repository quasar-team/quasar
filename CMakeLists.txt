# LICENSE:
# Copyright (c) 2015, CERN
# All rights reserved.
#
# Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
#
# 1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
#
# 2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
#
# THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO,
# THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS
# BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE
# GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
# LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

# Author: Piotr Nikiel <piotr@nikiel.info>
# Author: Damian Abalo Miron <damian.abalo@cern.ch>
# Author: Stefan Schlenker
# Author: Paris Moschovakos <paris.moschovakos@cern.ch>

# Floor = the lowest CMake the source actually needs; newer platform CMakes are covered by CI, not pinned here.
cmake_minimum_required(VERSION 3.16)
project(opc_ua)
# the line below is added to quasar to keep backwards compatibility for the transition period.
cmake_policy(SET CMP0065 NEW)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")

if(WIN32 AND MSVC)
    set(CMAKE_FIND_PACKAGE_PREFER_CONFIG TRUE)
    add_compile_definitions(NOMINMAX WIN32_LEAN_AND_MEAN NOGDI)
endif()

if(NOT ${PROJECT_SOURCE_DIR} STREQUAL ${PROJECT_BINARY_DIR})
message("Building out-of-source")
message("PROJECT_SOURCE_DIR= ${PROJECT_SOURCE_DIR}")
message("PROJECT_BINARY_DIR= ${PROJECT_BINARY_DIR}")
endif()

add_definitions(
	-DSUPPORT_XML_CONFIG
)

if(EXISTS ${PROJECT_SOURCE_DIR}/FrameworkInternals/build_config_selector.cmake)
	  include( ${PROJECT_SOURCE_DIR}/FrameworkInternals/build_config_selector.cmake )
else()
     message(FATAL_ERROR "Build configuration has not been chosen yet. Please run 'quasar.py set_build_config'")
endif()

include( ProjectSettings.cmake )

if(DEFINED ENV{XERCES_C_HOME} AND NOT "$ENV{XERCES_C_HOME}" STREQUAL "")
   list(PREPEND CMAKE_PREFIX_PATH "$ENV{XERCES_C_HOME}")
endif()
find_package(XercesC REQUIRED)
message(STATUS "Found xerces-c: ${XercesC_INCLUDE_DIRS}")
include_directories(${XercesC_INCLUDE_DIRS})

if(DEFINED ENV{XSD_HOME})
    include_directories($ENV{XSD_HOME}/include)
endif()

if(DEFINED ENV{LIBSSL_HOME} AND NOT "$ENV{LIBSSL_HOME}" STREQUAL "")
  list(PREPEND CMAKE_PREFIX_PATH "$ENV{LIBSSL_HOME}")
endif()
find_package(OpenSSL REQUIRED)
message(STATUS "Found OpenSSL: ${OpenSSL_VERSION}")
include_directories(${OPENSSL_INCLUDE_DIR})

if(DEFINED ENV{LIBXML2_HOME} AND NOT "$ENV{LIBXML2_HOME}" STREQUAL "")
  message(STATUS "Using libxml2 from path $ENV{LIBXML2_HOME}")
  list(PREPEND CMAKE_PREFIX_PATH "$ENV{LIBXML2_HOME}")
endif()
find_package(LibXml2 REQUIRED)
message(STATUS "Found libxml2: ${LIBXML2_INCLUDE_DIRS}")
include_directories(${LIBXML2_INCLUDE_DIRS})
list(APPEND XML_LIBS XercesC::XercesC LibXml2::LibXml2)

if(${BUILD_SERVER_SHARED_LIB})
	add_definitions(-DBUILDING_SHARED_OBJECT)
endif(${BUILD_SERVER_SHARED_LIB})

if(EXISTS "${PROJECT_SOURCE_DIR}/FrameworkInternals/EnabledModules/open62541-compat.url")
  set(BACKEND_OPEN62541 ON)
  message(STATUS "Using open62541 backend (enabled module)")
  add_definitions(-DBACKEND_OPEN62541)
  include_directories(${PROJECT_BINARY_DIR}/open62541-compat/extern/open62541/include)
else()
  set(BACKEND_UATOOLKIT ON)
  find_package(OpcUaToolkit REQUIRED)
  message(STATUS "Using UA Toolkit backend with FindOpcUaToolkit")
  add_definitions(-DBACKEND_UATOOLKIT)
endif()

if( ( NOT DEFINED IGNORE_DEFAULT_BOOST_SETUP ) OR ( IGNORE_DEFAULT_BOOST_SETUP STREQUAL "OFF" ) )
    message( STATUS "Setting up boost location and libraries using FrameworkInternals/BoostSetup.cmake")
    include( FrameworkInternals/BoostSetup.cmake )
else()
    message( STATUS "Automatic boost setup was set to be ignored (IGNORE_DEFAULT_BOOST_SETUP). Boost libs and includes must be defined elsewhere (e.g. in the build config)." )
    include_directories(${BOOST_PATH_HEADERS})  # this falls back to the old solution when we didn't yet use find_package(Boost)
endif()

find_package(Python3 COMPONENTS Interpreter REQUIRED)
set(PYTHON_COMMAND "${Python3_EXECUTABLE}")

set(DESIGN_FILE ${PROJECT_BINARY_DIR}/Design/DesignWithMeta.xml)

include_directories (
	${PROJECT_BINARY_DIR}/Device/generated
	${PROJECT_SOURCE_DIR}/Configuration  # this is to cover Configurator.h
	${SERVER_INCLUDE_DIRECTORIES}
	)

include_directories ( SYSTEM
	${PROJECT_BINARY_DIR}/Configuration
	)

if(${CMAKE_BUILD_TYPE} MATCHES Debug)
    set ( OPCUA_TOOLKIT_LIBS ${OPCUA_TOOLKIT_LIBS_DEBUG} )
else(${CMAKE_BUILD_TYPE} MATCHES Debug)
    set ( OPCUA_TOOLKIT_LIBS ${OPCUA_TOOLKIT_LIBS_RELEASE} )
endif(${CMAKE_BUILD_TYPE} MATCHES Debug)
list(APPEND OPCUA_TOOLKIT_LIBS OpenSSL::SSL OpenSSL::Crypto)
if(WIN32)
    list(APPEND OPCUA_TOOLKIT_LIBS crypt32)
endif()

set(QUASAR_TRANSFORM_SENSITIVE_FILES
	${PROJECT_SOURCE_DIR}/FrameworkInternals/transformDesign.py
	${PROJECT_SOURCE_DIR}/FrameworkInternals/DesignInspector.py
	${PROJECT_SOURCE_DIR}/FrameworkInternals/Oracle.py )
set(OPTIONAL_SERVER_MODULES)
include( FrameworkInternals/OptionalModules.cmake )

set(NATIVE_SERVER_MODULES AddressSpace Configuration Common Server Device Meta LogIt CalculatedVariables)
set(SERVER_MODULES ${NATIVE_SERVER_MODULES} ${OPTIONAL_SERVER_MODULES} ${CUSTOM_SERVER_MODULES})
set(OPTIONAL_MODULES_INCLUDES)
set(MODULES_OBJECTS)

# add all module include directories
set(MODULE_INCLUDES)
foreach(module ${SERVER_MODULES})
    FILE(GLOB SUBMODULE_INCLUDES ${PROJECT_SOURCE_DIR}/${module}/*/include)
    set(MODULE_INCLUDES ${MODULE_INCLUDES} ${PROJECT_SOURCE_DIR}/${module}/include ${PROJECT_BINARY_DIR}/${module}/include ${SUBMODULE_INCLUDES})
endforeach(module)
foreach(include ${MODULE_INCLUDES})
    include_directories(${include})
endforeach(include)

# add all module directories and add module objects
set(MODULES_IN_SOURCE_DIR ${NATIVE_SERVER_MODULES} ${CUSTOM_SERVER_MODULES})
foreach(module ${MODULES_IN_SOURCE_DIR})
    add_subdirectory( ${module} )
    set(MODULES_OBJECTS ${MODULES_OBJECTS} $<TARGET_OBJECTS:${module}>)
    add_dependencies( ${module} quasar_opcua_backend_is_ready )
endforeach(module)

foreach(module ${OPTIONAL_SERVER_MODULES})
    add_subdirectory( ${PROJECT_BINARY_DIR}/${module} ${PROJECT_BINARY_DIR}/${module} )  # listed twice, 1st is SOURCE_DIR 2nd is BINARY_DIR
    set(MODULES_OBJECTS ${MODULES_OBJECTS} $<TARGET_OBJECTS:${module}>)
endforeach(module)

add_custom_command(
    OUTPUT ${PROJECT_BINARY_DIR}/Design/validated.tmp
    WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}
    COMMAND ${PYTHON_COMMAND} ${PROJECT_SOURCE_DIR}/quasar.py validate_design --project_binary_dir ${PROJECT_BINARY_DIR}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${PROJECT_BINARY_DIR}/Design
    COMMAND ${CMAKE_COMMAND} -E touch ${PROJECT_BINARY_DIR}/Design/validated.tmp
    DEPENDS ${DESIGN_FILE}  ${PROJECT_SOURCE_DIR}/Design/Design.xsd
    )
add_custom_target(validateDesign DEPENDS  ${PROJECT_BINARY_DIR}/Design/validated.tmp )
# Everything generated from the merged design must wait for the merge (designWithMeta, in Meta/):
# the file-level DEPENDS on ${DESIGN_FILE} does not order targets across directories.
foreach(design_consumer validateDesign Configuration.hxx_GENERATED AddressSpaceGeneratedHeaders DeviceBase DeviceGeneratedHeaders)
  add_dependencies(${design_consumer} designWithMeta)
endforeach()

link_directories(
	${OPCUA_TOOLKIT_PATH}/lib
	${BOOST_PATH_LIBS}
	${SERVER_LINK_DIRECTORIES}
)
add_executable ( ${EXECUTABLE}
	${MODULES_OBJECTS}
	)
if(WIN32 AND MSVC)
    set_target_properties( ${EXECUTABLE} PROPERTIES RUNTIME_OUTPUT_DIRECTORY "bin$<0:>/" )
else()
    set_target_properties( ${EXECUTABLE} PROPERTIES RUNTIME_OUTPUT_DIRECTORY bin/ )
endif()

find_package(Threads REQUIRED)

set(TARGET_LIBS
        ${BOOST_LIBS}
        ${XML_LIBS}
        ${OPCUA_TOOLKIT_LIBS}
        ${QUASAR_SERVER_LIBS}
        ${SERVER_LINK_LIBRARIES}
        Threads::Threads
        )

option(ENABLE_QUASAR_SANITIZERS "Enable quasar sanitizers" OFF)
if(ENABLE_QUASAR_SANITIZERS)
    MESSAGE(STATUS "Enabling quasar sanitizers")
    include (${PROJECT_SOURCE_DIR}/cmake/QuasarSanitizers.cmake)
    enable_quasar_sanitizers(${EXECUTABLE})
endif()

target_link_libraries ( ${EXECUTABLE} ${TARGET_LIBS} )

if(BUILD_SERVER_SHARED_LIB)
        set( SERVER_SHARED_LIB_TARGET "${EXECUTABLE}Object" )
        add_library ( ${SERVER_SHARED_LIB_TARGET} SHARED ${MODULES_OBJECTS} )
        set_target_properties( ${SERVER_SHARED_LIB_TARGET} PROPERTIES LIBRARY_OUTPUT_DIRECTORY bin/ )
	target_link_libraries( ${SERVER_SHARED_LIB_TARGET} ${TARGET_LIBS})
endif(BUILD_SERVER_SHARED_LIB)

if(EXISTS ${PROJECT_SOURCE_DIR}/CMakeEpilogue.cmake)
	  MESSAGE("CMakeEpilogue found")
	  include (${PROJECT_SOURCE_DIR}/CMakeEpilogue.cmake)
endif(EXISTS ${PROJECT_SOURCE_DIR}/CMakeEpilogue.cmake)
