# Create a Windows .msi installer from a KDE Craft install tree.
#
# CPack's WIX generator packages every file listed in
# CPACK_INSTALLED_DIRECTORIES. KDE Craft has already installed Klyp and all of
# its dependencies (Qt, KF, MLT, plugins, ...) into KL_ROOT, so we wrap that
# whole tree into one MSI.
#
# Usage:
#   cmake -S packaging/windows/msi -B build-msi -DKL_ROOT=C:/CraftRoot
#   cpack --config build-msi/CPackConfig.cmake -G WIX

cmake_minimum_required(VERSION 3.16)
project(KlypMsi NONE)

set(KL_ROOT "" CACHE PATH "KDE Craft install root (CraftRoot)")
if(NOT KL_ROOT OR NOT EXISTS "${KL_ROOT}")
    message(FATAL_ERROR "Set -DKL_ROOT to the KDE Craft install root")
endif()

set(KL_VERSION "27.03.70" CACHE STRING "Klyp version string")

# Package the runtime parts of the Craft tree. Sub-folders that do not exist
# are skipped so this keeps working if Craft changes its layout.
set(installed_dirs "")
foreach(sub bin lib share plugins translations)
    if(EXISTS "${KL_ROOT}/${sub}")
        # CPACK_INSTALLED_DIRECTORIES takes "source;destination" pairs
        list(APPEND installed_dirs "${KL_ROOT}/${sub}" "${sub}")
    endif()
endforeach()

if(NOT installed_dirs)
    message(FATAL_ERROR "No installable folders found under ${KL_ROOT}")
endif()

set(CPACK_GENERATOR "WIX")
set(CPACK_WIX_VERSION 3)
set(CPACK_PACKAGE_NAME "Klyp")
set(CPACK_PACKAGE_VENDOR "Klyp")
set(CPACK_PACKAGE_VERSION "${KL_VERSION}")
set(CPACK_PACKAGE_INSTALL_DIRECTORY "Klyp")
set(CPACK_PACKAGE_FILE_NAME "Klyp-${KL_VERSION}-Windows-x86_64")
set(CPACK_PACKAGE_EXECUTABLES "kdenlive;Klyp")
set(CPACK_CREATE_DESKTOP_LINKS "kdenlive")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_LIST_DIR}/../../../COPYING")
set(CPACK_INSTALLED_DIRECTORIES ${installed_dirs})

include(CPack)
