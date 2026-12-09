# Sanity check
if(CORSIX_TH_DONE_TOP_LEVEL_CMAKE)
else()
  message(FATAL_ERROR "Please run CMake from the top-level directory instead of here.")
endif()

# Project Declaration
project(AnimView)

configure_file(config.h.in config.h)

# Generate source files list
# Note: do not use generic includes (*.cpp and such) this will break things with cmake
set(
  animview_source_files
  ${CMAKE_CURRENT_BINARY_DIR}/config.h
  app.cpp
  frmMain.cpp
  frmSprites.cpp
  th.cpp
  app.h
  backdrop.h
  frmMain.h
  frmSprites.h
  th.h
  AnimView.rc
)

include_directories(${CMAKE_CURRENT_BINARY_DIR})

# Declaration of the executable
if(APPLE)
  set(corsixth_icon_file ${CMAKE_SOURCE_DIR}/AnimView/Icon.icns)
  set_source_files_properties(${corsixth_icon_file} PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
  set(MACOSX_BUNDLE_ICON_FILE Icon.icns)

  add_executable(AnimView MACOSX_BUNDLE ${animview_source_files} ${corsixth_icon_file})

  set_target_properties(AnimView PROPERTIES LINK_FLAGS_MINSIZEREL "-dead_strip")
  set_target_properties(AnimView PROPERTIES XCODE_ATTRIBUTE_LD_RUNPATH_SEARCH_PATHS "@executable_path/../Frameworks")
else()
  add_executable(
    AnimView
    WIN32 # This prevents the dos console showing up
    ${animview_source_files}
  )
endif()

target_link_libraries(AnimView PRIVATE RncLib)

# Set language standard
set_property(TARGET AnimView PROPERTY CXX_STANDARD 17)
set_property(TARGET AnimView PROPERTY CXX_EXTENSIONS OFF)
set_property(TARGET AnimView PROPERTY CXX_STANDARD_REQUIRED ON)

## Finding libraries

# Find WxWidgets
# Try modern wxWidgets 3.3+ CONFIG package first
find_package(wxWidgets CONFIG QUIET COMPONENTS core base)

if(wxWidgets_FOUND)
  target_link_libraries(AnimView PRIVATE wx::core wx::base)
    message("  wxWidgets found test")
else()
  # Fallback for wxWidgets 3.2 and older
  find_package(wxWidgets COMPONENTS core base)
  if(wxWidgets_FOUND)
    include(${wxWidgets_USE_FILE})
    target_link_libraries(AnimView PRIVATE ${wxWidgets_LIBRARIES})
    message("  wxWidgets found")
  else()
    message("Make sure the path is correctly defined or set the environment variable WXWIN to the correct location")
    message(FATAL_ERROR "error: wxWidgets library not found, it is required to build")
  endif()
endif()

if(WIN32 AND TARGET wx::core)
  add_custom_command(TARGET AnimView POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
      $<TARGET_RUNTIME_DLLS:AnimView>
      $<TARGET_FILE_DIR:AnimView>
    COMMAND_EXPAND_LISTS
  )
endif()

if(MSVC)
  # We want to bind against the very latest versions of the MSVC runtimes
  add_definitions(/D "_BIND_TO_CURRENT_VCLIBS_VERSION=1")
endif()

if(APPLE)
  install(TARGETS AnimView BUNDLE DESTINATION .)

  # Fix the macOS bundle to include required libraries (create a redistributable app)
  install(
    CODE
      "
    INCLUDE(BundleUtilities)
    SET(BU_CHMOD_BUNDLE_ITEMS ON)
    FIXUP_BUNDLE(\"${CMAKE_INSTALL_PREFIX}/AnimView.app\" \"\" \"\")
    "
  )
else()
  install(TARGETS AnimView RUNTIME DESTINATION AnimView)
  install(FILES ../LICENSE.txt DESTINATION AnimView)
endif()

set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT AnimView)
