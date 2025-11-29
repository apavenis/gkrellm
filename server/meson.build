# SPDX-FileCopyrightText: 2025 Stefan Gehn <stefan+gkrellm@srcbox.net>
# SPDX-License-Identifier: CC0-1.0

gkrellmd_c_args = [
  '-DGKRELLM_SERVER',
]

gkrellmd_sources = [
  '../shared/log.c',
  'mail.c',
  'main.c',
  'monitor.c',
  'plugins.c',
  'sysdeps-unix.c',
  'utils.c',
]

if host_machine.system() == 'windows'
  win32_resource_file = configure_file(
    configuration: gkrellm_version_config,
    input: 'win32-resource.rc.in',
    output: 'win32-resource.rc',
  )
  gkrellmd_sources += windows.compile_resources(win32_resource_file)
endif

gkrellmd_version_file = configure_file(
  configuration: gkrellm_version_config,
  input: 'gkrellmd-version.h.in',
  output: 'gkrellmd-version.h',
)

gkrellmd_deps = [
  declare_dependency(sources: gkrellmd_version_file),
]

executable(
  'gkrellmd',
  gkrellmd_sources,
  c_args: gkrellmd_c_args,
  dependencies: common_deps + gkrellmd_deps,
  implib: 'gkrellmd',
  include_directories: include_directories(
    '../shared',
  ),
  install: true,
  win_subsystem: 'console',
)

install_headers(
  'gkrellmd.h',
  gkrellmd_version_file,
  subdir: 'gkrellm2',
)

# FIXME: dependency won't work as a submodule on windows, link_args only work in pkg-config files
gkrellmd_dep = declare_dependency(
  include_directories: '.',
  link_args: host_machine.system() == 'windows' ? ['-L${libdir}', '-lgkrellmd'] : [],
)

pkg.generate(
  description: 'Extensible system monitoring application server',
  name: 'gkrellmd',
  libraries: gkrellmd_dep,
  requires: glib_dep,
)