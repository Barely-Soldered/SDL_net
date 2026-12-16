project(
  'SDL3_net',
  'c',
  version: '3.2.0',
  license: 'Zlib',
  meson_version: '>= 1.0.0',
  default_options: [
    'c_std=c99',
    'warning_level=1',
    'default_library=static',
  ],
)

cc = meson.get_compiler('c')

sdl3_dep = dependency('sdl3')

sdl3_net_sources = files('src/SDL_net.c')

sdl3_net_internal_inc = include_directories('include')
sdl3_net_public_inc = include_directories('include', is_system: true)

sdl3_net_system_deps = []
if host_machine.system() == 'windows'
  sdl3_net_system_deps += cc.find_library('ws2_32', required: true)
  sdl3_net_system_deps += cc.find_library('iphlpapi', required: true)
endif

sdl3_net_lib = static_library(
  'SDL3_net',
  sdl3_net_sources,
  include_directories: sdl3_net_internal_inc,
  dependencies: [sdl3_dep] + sdl3_net_system_deps,
)

sdl3_net_dep = declare_dependency(
  link_with: sdl3_net_lib,
  include_directories: sdl3_net_public_inc,
  dependencies: [sdl3_dep] + sdl3_net_system_deps,
)

meson.override_dependency('SDL3_net', sdl3_net_dep)
meson.override_dependency('sdl3-net', sdl3_net_dep)
