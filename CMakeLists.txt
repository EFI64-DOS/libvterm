# SPDX-License-Identifier: MIT
if(COMMAND prepare_source)
    prepare_source(libvterm neovim/libvterm 934bc2fbf21800ac3458a499df8820ca5fb45fd3 include/vterm.h)
endif()
file(GLOB sources CONFIGURE_DEPENDS upstream/src/*.c)
add_library(vterm STATIC ${sources})
target_include_directories(vterm PUBLIC upstream/include PRIVATE upstream/src)
target_compile_options(vterm PRIVATE -Os -U_MSC_VER)
target_link_libraries(vterm PUBLIC EFI64DOS::runtime)
