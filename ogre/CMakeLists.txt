
if (WIN32)
        FetchContent_Declare(
                directx
                URL https://prdownloads.sourceforge.net/rigs-of-rods/DirectX-SDK.zip
                URL_MD5 0bcec91bafb4d6727ca538be40ba2c39
        )
        FetchContent_MakeAvailable(directx)
endif ()

ExternalProject_Add(
        ogre
        DEPENDS ${OGRE_DEPS}
        # OGRE master, pinned to one commit (14.6.5 in development, with PRs 3976, 3987 and 3988) - a commit hash can't be fetched shallow
        URL https://github.com/OGRECave/ogre/archive/93e9825481275904650105ada0efe0ab5920456e.tar.gz
        PATCH_COMMAND ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/vulkan-video-modes.patch && ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/lod-index-type.patch && ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/lod-dummy-triangle.patch && ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/lod-config-init.patch && ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/dds-block-align.patch && ${PATCH_TOOL_SCRIPT} ${CMAKE_CURRENT_SOURCE_DIR}/d3d11-bc-mip-box.patch
        CMAKE_ARGS
        -DCMAKE_INSTALL_PREFIX=${DEPENDENCIES_OUTPUT_DIR}
        -DOGRE_DEPENDENCIES_DIR=${DEPENDENCIES_OUTPUT_DIR}
        -DDXSDK_DIR=${directx_SOURCE_DIR}
        -DCMAKE_POLICY_VERSION_MINIMUM=3.5
        -DOGRE_BUILD_COMPONENT_BITES=ON
        -DOGRE_BUILD_COMPONENT_CSHARP=OFF
        -DOGRE_BUILD_COMPONENT_JAVA=OFF
        -DOGRE_BUILD_COMPONENT_PYTHON=OFF
        -DOGRE_BUILD_COMPONENT_VOLUME=OFF
        -DOGRE_BUILD_PLUGIN_BSP=OFF
        -DOGRE_BUILD_PLUGIN_PCZ=OFF
        -DOGRE_BUILD_PLUGIN_CG=OFF
        -DOGRE_BUILD_PLUGIN_GLSLANG=ON
        -DOGRE_BUILD_RENDERSYSTEM_GL3PLUS=ON
        -DOGRE_BUILD_RENDERSYSTEM_GLES2=OFF
        -DOGRE_BUILD_RENDERSYSTEM_VULKAN=ON
        -DOGRE_BUILD_SAMPLES=OFF
        -DOGRE_BUILD_TOOLS=ON
        -DOGRE_RESOURCEMANAGER_STRICT=0
        -DOGRE_NODELESS_POSITIONING=ON
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
        -DCMAKE_CXX_FLAGS=${CMAKE_CXX_FLAGS}
        -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
        -DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}
        -DCMAKE_C_COMPILER_LAUNCHER=${CMAKE_C_COMPILER_LAUNCHER}
        -DCMAKE_CXX_COMPILER_LAUNCHER=${CMAKE_CXX_COMPILER_LAUNCHER}
)

# The patches apply to the pristine OGRE source only: when a patch changes or one is added, extract the
# archive again (it stays cached in the Download folder) instead of patching the already patched source.
file(GLOB OGRE_PATCH_FILES ${CMAKE_CURRENT_SOURCE_DIR}/*.patch)
ExternalProject_Add_StepDependencies(ogre download ${OGRE_PATCH_FILES})
