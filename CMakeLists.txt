
cmake_minimum_required(VERSION 3.24)

project(RushX LANGUAGES CXX RC)

# Rush-x currently targets Windows x64/MSVC.
if(NOT WIN32 OR NOT MSVC)
    message(FATAL_ERROR "Rush-x currently requires Windows x64 and the MSVC toolchain.")
endif()

if(NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "Rush-x must be built for x64 (64-bit).")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(RUSH_SRC_DIR       "${CMAKE_CURRENT_SOURCE_DIR}/src")
set(RUSH_EXTERNALS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/externals")
set(RUSH_BIN_DIR       "${CMAKE_BINARY_DIR}/bin")


# ============================================================
# OLD DIRECTORY FILTER
# ============================================================

# Remove every path containing a directory named "old".
# Works recursively and ignores casing:
# old / Old / OLD
function(rush_filter_old_paths output)
    set(_filtered_paths "")

    foreach(_path IN LISTS ARGN)
        get_filename_component(
            _absolute_path
            "${_path}"
            ABSOLUTE
            BASE_DIR "${CMAKE_CURRENT_SOURCE_DIR}"
        )

        file(RELATIVE_PATH
            _relative_path
            "${CMAKE_CURRENT_SOURCE_DIR}"
            "${_absolute_path}"
        )

        file(TO_CMAKE_PATH "${_relative_path}" _normalized_path)
        string(TOLOWER "${_normalized_path}" _normalized_path)

        if(NOT _normalized_path MATCHES "(^|/)old(/|$)")
            list(APPEND _filtered_paths "${_path}")
        endif()
    endforeach()

    set(${output} "${_filtered_paths}" PARENT_SCOPE)
endfunction()


# ============================================================
# INCLUDE DIRECTORIES
# ============================================================

file(GLOB_RECURSE RUSH_ALL_DIRS
    LIST_DIRECTORIES true
    CONFIGURE_DEPENDS
    "${RUSH_SRC_DIR}/*"
    "${RUSH_EXTERNALS_DIR}/*"
)

set(RUSH_INCLUDE_CANDIDATES
    "${RUSH_SRC_DIR}"
    "${RUSH_EXTERNALS_DIR}"
)

foreach(_dir IN LISTS RUSH_ALL_DIRS)
    if(IS_DIRECTORY "${_dir}")
        list(APPEND RUSH_INCLUDE_CANDIDATES "${_dir}")
    endif()
endforeach()

# Exclude old directories.
rush_filter_old_paths(
    RUSH_INCLUDE_DIRS
    ${RUSH_INCLUDE_CANDIDATES}
)

list(REMOVE_DUPLICATES RUSH_INCLUDE_DIRS)


# ============================================================
# EXTERNAL LIBRARIES
# ============================================================

file(GLOB_RECURSE RUSH_EXTERNAL_LIB_FILES
    CONFIGURE_DEPENDS
    "${RUSH_EXTERNALS_DIR}/*.lib"
)

# Exclude libraries inside old directories.
rush_filter_old_paths(
    RUSH_EXTERNAL_LIB_FILES
    ${RUSH_EXTERNAL_LIB_FILES}
)

set(RUSH_EXTERNAL_LIB_DIRS "")

foreach(_lib IN LISTS RUSH_EXTERNAL_LIB_FILES)
    get_filename_component(_lib_dir "${_lib}" DIRECTORY)
    list(APPEND RUSH_EXTERNAL_LIB_DIRS "${_lib_dir}")
endforeach()

list(REMOVE_DUPLICATES RUSH_EXTERNAL_LIB_DIRS)


# ============================================================
# CONFIGURATION INFORMATION
# ============================================================

message(STATUS "Rush-x source directory: ${RUSH_SRC_DIR}")
message(STATUS "Rush-x externals directory: ${RUSH_EXTERNALS_DIR}")
message(STATUS "Directories named 'old' will be ignored.")

if(RUSH_EXTERNAL_LIB_FILES)
    message(STATUS "Found ${RUSH_EXTERNAL_LIB_FILES} external .lib file(s).")
else()
    message(STATUS "No external .lib files found.")
endif()


# ============================================================
# BUILD OPTIONS
# ============================================================

option(RUSH_BUILD_KERNELX
    "Build kernelx.dll" ON
)

option(RUSH_BUILD_COMBASE
    "Build combase.dll" OFF
)

option(RUSH_BUILD_ETWPLUS
    "Build EtwPlus.dll" OFF
)

option(RUSH_BUILD_MMDEVAPI
    "Build MMDevAPI.dll" ON
)

option(RUSH_BUILD_D3D12_X
    "Build d3d12_x.dll" ON
)

option(RUSH_BUILD_LAUNCHER
    "Build RushLauncher.exe" OFF
)

set(RUSH_D3D12_EXTRA_LIBS "" CACHE STRING
    "Additional libraries for d3d12_x.dll"
)

set(RUSH_LAUNCHER_EXTRA_LIBS "" CACHE STRING
    "Additional libraries for RushLauncher.exe"
)


# ============================================================
# COMMON TARGET CONFIGURATION
# ============================================================

function(rush_configure_target target)

    target_include_directories(${target} PRIVATE
        ${RUSH_INCLUDE_DIRS}
    )

    if(RUSH_EXTERNAL_LIB_DIRS)
        target_link_directories(${target} PRIVATE
            ${RUSH_EXTERNAL_LIB_DIRS}
        )
    endif()

    target_compile_definitions(${target} PRIVATE
        WIN32_LEAN_AND_MEAN
        NOMINMAX
        _CRT_SECURE_NO_WARNINGS
    )

    target_compile_options(${target} PRIVATE
        /W3
        /utf-8
        /permissive-
    )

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


# ============================================================
# DLL HELPER
# ============================================================

function(rush_add_dll target)
    add_library(${target} SHARED ${ARGN})

    rush_configure_target(${target})

    set_target_properties(${target} PROPERTIES
        PREFIX ""
        OUTPUT_NAME "${target}"
    )
endfunction()


# ============================================================
# KERNELX
# ============================================================

if(RUSH_BUILD_KERNELX)

    set(_kernelx_source
        "${RUSH_SRC_DIR}/backend/kernelx/kernelx.cpp"
    )

    rush_filter_old_paths(
        _kernelx_sources
        "${_kernelx_source}"
    )

    if(_kernelx_sources)
        rush_add_dll(kernelx ${_kernelx_sources})
    else()
        message(WARNING "kernelx skipped: its source is inside an old directory.")
    endif()

endif()


# ============================================================
# COMBASE
# ============================================================

if(RUSH_BUILD_COMBASE)

    set(_combase_source
        "${RUSH_SRC_DIR}/backend/combase.cpp"
    )

    rush_filter_old_paths(
        _combase_sources
        "${_combase_source}"
    )

    if(_combase_sources)
        rush_add_dll(combase ${_combase_sources})
    else()
        message(WARNING "combase skipped: its source is inside an old directory.")
    endif()

endif()


# ============================================================
# ETWPLUS
# ============================================================

if(RUSH_BUILD_ETWPLUS)

    set(_etwplus_source
        "${RUSH_SRC_DIR}/backend/EtwPlus/EtwPlus.cpp"
    )

    rush_filter_old_paths(
        _etwplus_sources
        "${_etwplus_source}"
    )

    if(_etwplus_sources)
        rush_add_dll(EtwPlus ${_etwplus_sources})
    else()
        message(WARNING "EtwPlus skipped: its source is inside an old directory.")
    endif()

endif()


# ============================================================
# MMDEVAPI
# ============================================================

if(RUSH_BUILD_MMDEVAPI)

    set(_mmdevapi_source
        "${RUSH_SRC_DIR}/backend/kernelx/MMDevAPI/WinDurango.MMDevAPI.cpp"
    )

    set(_mmdevapi_def
        "${RUSH_SRC_DIR}/backend/kernelx/MMDevAPI/Exports.def"
    )

    if(NOT EXISTS "${_mmdevapi_source}")
        message(FATAL_ERROR "MMDevAPI source not found: ${_mmdevapi_source}")
    endif()

    rush_filter_old_paths(
        _mmdevapi_sources
        "${_mmdevapi_source}"
    )

    if(_mmdevapi_sources)

        rush_add_dll(MMDevAPI ${_mmdevapi_sources})

        rush_filter_old_paths(
            _mmdevapi_def_filtered
            "${_mmdevapi_def}"
        )

        if(_mmdevapi_def_filtered AND EXISTS "${_mmdevapi_def}")
            target_link_options(MMDevAPI PRIVATE
                "/DEF:${_mmdevapi_def}"
            )
        endif()

        target_link_libraries(MMDevAPI PRIVATE
            user32
        )

    else()
        message(WARNING "MMDevAPI skipped: its source is inside an old directory.")
    endif()

endif()


# ============================================================
# D3D12_X
# ============================================================

if(RUSH_BUILD_D3D12_X)

    set(_d3d12x_main
        "${RUSH_SRC_DIR}/backend/d3d12_x/d3d12/onrush_d3d12_x.cpp"
    )

    set(_d3d12x_sampler
        "${RUSH_SRC_DIR}/backend/d3d12_x/xbox_sampler_translator.cpp"
    )

    if(NOT EXISTS "${_d3d12x_main}" OR NOT EXISTS "${_d3d12x_sampler}")
        message(FATAL_ERROR
            "d3d12_x source files are missing. Check src/backend/translator/d3d12_x/."
        )
    endif()

    rush_filter_old_paths(
        _d3d12x_sources
        "${_d3d12x_main}"
        "${_d3d12x_sampler}"
    )

    if(_d3d12x_sources)

        rush_add_dll(d3d12_x ${_d3d12x_sources})

        if(TARGET kernelx)
            target_link_libraries(d3d12_x PRIVATE kernelx)
            add_dependencies(d3d12_x kernelx)
        else()
            message(WARNING
                "kernelx target is disabled; d3d12_x will not link against kernelx.lib."
            )
        endif()

        if(RUSH_D3D12_EXTRA_LIBS)
            target_link_libraries(d3d12_x PRIVATE
                ${RUSH_D3D12_EXTRA_LIBS}
            )
        endif()

    else()
        message(WARNING "d3d12_x skipped: all its sources are inside old directories.")
    endif()

endif()


# ============================================================
# LAUNCHER
# ============================================================

if(RUSH_BUILD_LAUNCHER)

    set(_launcher_main
        "${RUSH_SRC_DIR}/launcher/OnRushLauncher.cpp"
    )

    set(_launcher_rc
        "${RUSH_SRC_DIR}/launcher/launcher.rc"
    )

    if(NOT EXISTS "${_launcher_main}")
        message(FATAL_ERROR "Launcher source not found: ${_launcher_main}")
    endif()

    rush_filter_old_paths(
        _launcher_sources
        "${_launcher_main}"
    )

    if(_launcher_sources)

        rush_filter_old_paths(
            _launcher_resources
            "${_launcher_rc}"
        )

        add_executable(RushLauncher WIN32
            ${_launcher_sources}
        )

        if(_launcher_resources AND EXISTS "${_launcher_rc}")
            target_sources(RushLauncher PRIVATE
                ${_launcher_resources}
            )
        endif()

        rush_configure_target(RushLauncher)

        target_link_options(RushLauncher PRIVATE
            "/SUBSYSTEM:WINDOWS"
            "/MANIFEST:EMBED"
        )

        if(RUSH_LAUNCHER_EXTRA_LIBS)
            target_link_libraries(RushLauncher PRIVATE
                ${RUSH_LAUNCHER_EXTRA_LIBS}
            )
        endif()

    else()
        message(WARNING "RushLauncher skipped: its source is inside an old directory.")
    endif()

endif()


# ============================================================
# BUILD SUMMARY
# ============================================================

message(STATUS "")
message(STATUS "========== Rush-x build targets ==========")

foreach(_target kernelx combase EtwPlus MMDevAPI d3d12_x RushLauncher)

    if(TARGET ${_target})
        message(STATUS "  [enabled]  ${_target}")
    else()
        message(STATUS "  [disabled] ${_target}")
    endif()

endforeach()

message(STATUS "==========================================")
message(STATUS "")