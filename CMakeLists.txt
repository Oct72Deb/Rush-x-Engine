
cmake_minimum_required(VERSION 3.24)
project(RushX LANGUAGES CXX RC)

if(NOT WIN32 OR NOT MSVC)
    message(FATAL_ERROR "Rush-x currently requires Windows x64 and the MSVC toolchain.")
endif()
if(NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "Rush-x must be built for x64 (64-bit).")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(RUSH_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src")
set(RUSH_EXTERNALS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/externals")
set(RUSH_BIN_DIR "${CMAKE_BINARY_DIR}/bin")

# Each component under src has its own ON/OFF switch.
option(RUSH_BUILD_KERNELX  "Build kernelx.dll" ON)
option(RUSH_BUILD_COMBASE  "Build combase.dll" OFF)
option(RUSH_BUILD_ETWPLUS  "Build EtwPlus.dll" OFF)
option(RUSH_BUILD_MMDEVAPI "Build MMDevAPI.dll" ON)
option(RUSH_BUILD_D3D12_X  "Build d3d12_x.dll" ON)
option(RUSH_BUILD_LAUNCHER "Build RushLauncher.exe" OFF)
option(RUSH_BUILD_RL_DLSS  "Build rl_dlss.dll (requires NVIDIA DLSS SDK)" OFF)

set(RUSH_DLSS_SDK_DIR "" CACHE PATH "Path to the extracted NVIDIA DLSS SDK")
set(RUSH_D3D12_EXTRA_LIBS "" CACHE STRING "Additional libraries for d3d12_x.dll")
set(RUSH_LAUNCHER_EXTRA_LIBS "" CACHE STRING "Additional libraries for RushLauncher.exe")

# Collect C/C++ sources recursively. Directories named old are ignored.
function(rush_collect_sources output component_dir)
    file(GLOB_RECURSE _sources CONFIGURE_DEPENDS
        "${component_dir}/*.cpp"
        "${component_dir}/*.c"
    )
    set(_filtered "")
    foreach(_source IN LISTS _sources)
        file(RELATIVE_PATH _relative "${component_dir}" "${_source}")
        file(TO_CMAKE_PATH "${_relative}" _relative)
        string(TOLOWER "${_relative}" _relative)
        if(NOT _relative MATCHES "(^|/)old(/|$)")
            list(APPEND _filtered "${_source}")
        endif()
    endforeach()
    set(${output} "${_filtered}" PARENT_SCOPE)
endfunction()

# All src subdirectories are include paths; this covers shared/header-only
# folders such as src/common without creating an unnecessary DLL for them.
file(GLOB_RECURSE RUSH_ALL_DIRS LIST_DIRECTORIES true CONFIGURE_DEPENDS
    "${RUSH_SRC_DIR}/*"
)
set(RUSH_INCLUDE_DIRS "${RUSH_SRC_DIR}")
foreach(_dir IN LISTS RUSH_ALL_DIRS)
    if(IS_DIRECTORY "${_dir}")
        file(RELATIVE_PATH _relative "${RUSH_SRC_DIR}" "${_dir}")
        file(TO_CMAKE_PATH "${_relative}" _relative)
        string(TOLOWER "${_relative}" _relative)
        if(NOT _relative MATCHES "(^|/)old(/|$)")
            list(APPEND RUSH_INCLUDE_DIRS "${_dir}")
        endif()
    endif()
endforeach()

set(RUSH_EXTERNAL_LIB_DIRS "")
if(EXISTS "${RUSH_EXTERNALS_DIR}")
    list(APPEND RUSH_INCLUDE_DIRS "${RUSH_EXTERNALS_DIR}")
    file(GLOB_RECURSE _external_libs CONFIGURE_DEPENDS
        "${RUSH_EXTERNALS_DIR}/*.lib"
    )
    foreach(_lib IN LISTS _external_libs)
        file(RELATIVE_PATH _relative "${RUSH_EXTERNALS_DIR}" "${_lib}")
        file(TO_CMAKE_PATH "${_relative}" _relative)
        string(TOLOWER "${_relative}" _relative)
        if(NOT _relative MATCHES "(^|/)old(/|$)")
            get_filename_component(_lib_dir "${_lib}" DIRECTORY)
            list(APPEND RUSH_EXTERNAL_LIB_DIRS "${_lib_dir}")
        endif()
    endforeach()
endif()
list(REMOVE_DUPLICATES RUSH_INCLUDE_DIRS)
list(REMOVE_DUPLICATES RUSH_EXTERNAL_LIB_DIRS)

function(rush_configure_target target)
    target_include_directories(${target} PRIVATE ${RUSH_INCLUDE_DIRS})
    if(RUSH_EXTERNAL_LIB_DIRS)
        target_link_directories(${target} PRIVATE ${RUSH_EXTERNAL_LIB_DIRS})
    endif()
    target_compile_definitions(${target} PRIVATE
        WIN32_LEAN_AND_MEAN NOMINMAX _CRT_SECURE_NO_WARNINGS
    )
    target_compile_options(${target} PRIVATE /W3 /utf-8 /permissive-)
    set_target_properties(${target} PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${RUSH_BIN_DIR}"
        LIBRARY_OUTPUT_DIRECTORY "${RUSH_BIN_DIR}"
        ARCHIVE_OUTPUT_DIRECTORY "${RUSH_BIN_DIR}"
        VS_DEBUGGER_WORKING_DIRECTORY "${RUSH_BIN_DIR}"
    )
    foreach(_config DEBUG RELEASE RELWITHDEBINFO MINSIZEREL)
        set_target_properties(${target} PROPERTIES
            RUNTIME_OUTPUT_DIRECTORY_${_config} "${RUSH_BIN_DIR}"
            LIBRARY_OUTPUT_DIRECTORY_${_config} "${RUSH_BIN_DIR}"
            ARCHIVE_OUTPUT_DIRECTORY_${_config} "${RUSH_BIN_DIR}"
        )
    endforeach()
endfunction()

function(rush_add_dll target)
    add_library(${target} SHARED ${ARGN})
    rush_configure_target(${target})
    set_target_properties(${target} PROPERTIES PREFIX "" OUTPUT_NAME "${target}")
endfunction()

# src/kernelx -> kernelx.dll
if(RUSH_BUILD_KERNELX)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/kernelx")
    if(_sources)
        rush_add_dll(kernelx ${_sources})
    else()
        message(WARNING "kernelx enabled, but src/kernelx has no C/C++ source files.")
    endif()
endif()

# src/combase -> combase.dll
if(RUSH_BUILD_COMBASE)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/combase")
    if(_sources)
        rush_add_dll(combase ${_sources})
    else()
        message(WARNING "combase enabled, but src/combase has no C/C++ source files.")
    endif()
endif()

# src/EtwPlus -> EtwPlus.dll
if(RUSH_BUILD_ETWPLUS)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/EtwPlus")
    if(_sources)
        rush_add_dll(EtwPlus ${_sources})
    else()
        message(WARNING "EtwPlus enabled, but src/EtwPlus has no C/C++ source files.")
    endif()
endif()

# src/MMDevAPI -> MMDevAPI.dll
if(RUSH_BUILD_MMDEVAPI)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/MMDevAPI")
    if(_sources)
        rush_add_dll(MMDevAPI ${_sources})
        set(_exports "${RUSH_SRC_DIR}/MMDevAPI/Exports.def")
        if(EXISTS "${_exports}")
            target_link_options(MMDevAPI PRIVATE "/DEF:${_exports}")
        endif()
        target_link_libraries(MMDevAPI PRIVATE user32)
    else()
        message(WARNING "MMDevAPI enabled, but src/MMDevAPI has no C/C++ source files.")
    endif()
endif()

# src/d3d12_x -> d3d12_x.dll
if(RUSH_BUILD_D3D12_X)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/d3d12_x")
    if(_sources)
        rush_add_dll(d3d12_x ${_sources})
        if(TARGET kernelx)
            target_link_libraries(d3d12_x PRIVATE kernelx)
            add_dependencies(d3d12_x kernelx)
        else()
            message(WARNING "d3d12_x is enabled without kernelx; linking may fail if kernelx symbols are required.")
        endif()
        if(RUSH_D3D12_EXTRA_LIBS)
            target_link_libraries(d3d12_x PRIVATE ${RUSH_D3D12_EXTRA_LIBS})
        endif()
    else()
        message(WARNING "d3d12_x enabled, but src/d3d12_x has no C/C++ source files.")
    endif()
endif()

# src/launcher -> RushLauncher.exe
if(RUSH_BUILD_LAUNCHER)
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/launcher")
    if(_sources)
        add_executable(RushLauncher WIN32 ${_sources})
        set(_resource "${RUSH_SRC_DIR}/launcher/launcher.rc")
        if(EXISTS "${_resource}")
            target_sources(RushLauncher PRIVATE "${_resource}")
        endif()
        rush_configure_target(RushLauncher)
        target_link_options(RushLauncher PRIVATE "/SUBSYSTEM:WINDOWS" "/MANIFEST:EMBED")
        if(RUSH_LAUNCHER_EXTRA_LIBS)
            target_link_libraries(RushLauncher PRIVATE ${RUSH_LAUNCHER_EXTRA_LIBS})
        endif()
    else()
        message(WARNING "Launcher enabled, but src/launcher has no C/C++ source files.")
    endif()
endif()

# src/rl_dlss -> rl_dlss.dll. This module is separate because NGX is proprietary.
if(RUSH_BUILD_RL_DLSS)
    set(_dlss_header "${RUSH_DLSS_SDK_DIR}/include/nvsdk_ngx.h")
    set(_dlss_library "${RUSH_DLSS_SDK_DIR}/lib/Windows_x86_64/x64/nvsdk_ngx_s.lib")
    if(NOT EXISTS "${_dlss_header}" OR NOT EXISTS "${_dlss_library}")
        message(FATAL_ERROR "rl_dlss requires the NVIDIA DLSS SDK. Set RUSH_DLSS_SDK_DIR to its extracted directory.")
    endif()
    rush_collect_sources(_sources "${RUSH_SRC_DIR}/rl_dlss")
    if(_sources)
        rush_add_dll(rl_dlss ${_sources})
        target_include_directories(rl_dlss PRIVATE "${RUSH_DLSS_SDK_DIR}/include")
        target_link_libraries(rl_dlss PRIVATE "${_dlss_library}" advapi32 user32 d3d12)
    else()
        message(WARNING "rl_dlss enabled, but src/rl_dlss has no C/C++ source files.")
    endif()
endif()

message(STATUS "")
message(STATUS "========== Rush-x build targets ==========")
foreach(_target kernelx combase EtwPlus MMDevAPI d3d12_x RushLauncher rl_dlss)
    if(TARGET ${_target})
        message(STATUS "  [enabled]  ${_target}")
    else()
        message(STATUS "  [disabled] ${_target}")
    endif()
endforeach()
message(STATUS "  [headers]  src/common (shared/header-only)")
message(STATUS "==========================================")
message(STATUS "")
