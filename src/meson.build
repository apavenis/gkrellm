# SPDX-FileCopyrightText: 2025 Stefan Gehn <stefan+gkrellm@srcbox.net>
# SPDX-License-Identifier: CC0-1.0

gkrellm_c_args = [
  '-DGKRELLM_CLIENT',
  '-DGSEAL_ENABLE',
  '-DGTK_DISABLE_DEPRECATED',
]

math_dep = cc.find_library('m', required: false)

# Uses -isystem to avoid deprecation warnings for glib types referenced in gtk2 headers
gtk2_dep = dependency('gtk+-2.0', version: '>= 2.24', include_type: 'system')

# ntlm option (used in pop3/imap mail code)
ntlm_dep = dependency('libntlm', required: get_option('ntlm'))
if ntlm_dep.found()
  gkrellm_c_args += '-DHAVE_NTLM'
endif

# ssl option (used in pop3/imap mail code)
ssl_dep = dependency(get_option('ssl-backend'), required: get_option('ssl'))
if ssl_dep.found()
  # TODO: make SSL defines an either-or
  gkrellm_c_args += '-DHAVE_SSL'
  if get_option('ssl-backend') == 'gnutls'
    gkrellm_c_args += '-DHAVE_GNUTLS'
  endif
endif

# x11 option
x11_opt = get_option('x11').disable_auto_if(host_machine.system() == 'windows')
x11_dep = dependency('x11', required: x11_opt)
x11_ice_dep = dependency('ice', required: x11_opt)
x11_sm_dep = dependency('sm', required: x11_opt)

gkrellm_sources = [
  '../shared/log.c',
  'alerts.c',
  'base64.c',
  'battery.c',
  'chart.c',
  'client.c',
  'clock.c',
  'config.c',
  'cpu.c',
  'deprecated.c',
  'disk.c',
  'fs.c',
  'gui.c',
  'hostname.c',
  'inet.c',
  'krell.c',
  'mail.c',
  'main.c',
  'mem.c',
  'net.c',
  'panel.c',
  'pixops.c',
  'plugins.c',
  'proc.c',
  'sensors.c',
  'sysdeps-unix.c',
  'uptime.c',
  'utils.c',
]

if host_machine.system() == 'windows'
  gkrellm_sources += 'winops-win32.c'
  win32_resource_file = configure_file(
    configuration: gkrellm_version_config,
    input: 'win32-resource.rc.in',
    output: 'win32-resource.rc',
  )
  gkrellm_sources += windows.compile_resources(
    win32_resource_file,
    include_directories: include_directories('.'),
  )
elif not x11_opt.disabled()
  gkrellm_sources += 'winops-x11.c'
elif host_machine.system() == 'darwin'
  gkrellm_sources += 'winops-gtk-mac.c'
endif

gkrellm_version_file = configure_file(
  configuration: gkrellm_version_config,
  input: 'gkrellm-version.h.in',
  output: 'gkrellm-version.h',
)

gkrellm_deps = [
  declare_dependency(sources: gkrellm_version_file),
  gtk2_dep,
  math_dep,
  ntlm_dep,
  ssl_dep,
  x11_dep,
  x11_ice_dep,
  x11_sm_dep,
]

executable(
  'gkrellm',
  gkrellm_sources,
  c_args: gkrellm_c_args,
  dependencies: common_deps + gkrellm_deps,
  implib: 'gkrellm',
  include_directories: include_directories(
    '..',
    '../shared',
  ),
  install: true,
  win_subsystem: 'windows',
)

install_headers(
  'gkrellm.h',
  'gkrellm-public-proto.h',
  gkrellm_version_file,
  subdir: 'gkrellm2',
)

# FIXME: dependency won't work as a submodule on windows, link_args only work in pkg-config files
gkrellm_dep = declare_dependency(
  include_directories: '.',
  link_args: host_machine.system() == 'windows' ? ['-L${libdir}', '-lgkrellm'] : [],
)

pkg.generate(
  description: 'Extensible system monitoring application',
  name: 'gkrellm',
  libraries: gkrellm_dep,
  requires: gtk2_dep,
)