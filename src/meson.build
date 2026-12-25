# SPDX-FileCopyrightText: 2025 Stefan Gehn <stefan+gkrellm@srcbox.net>
# SPDX-License-Identifier: CC0-1.0

gkrellm_c_args = [
  '-DGKRELLM_CLIENT',
  '-DGDK_DISABLE_DEPRECATION_WARNINGS', # TODO: port deprecated widgets
]

math_dep = cc.find_library('m', required: false)

# Uses -isystem to avoid deprecation warnings for glib types referenced in gtk3 headers
gtk3_dep = dependency('gtk+-3.0', version: '>= 3.22', include_type: 'system')

cairo_dep = dependency('cairo')

gkrellm_deps = [
  cairo_dep,
  gtk3_dep,
  math_dep,
]

# ntlm option (used in pop3/imap mail code)
ntlm_dep = dependency('libntlm', required: get_option('ntlm'))
if ntlm_dep.found()
  gkrellm_c_args += '-DHAVE_NTLM'
  gkrellm_deps += ntlm_dep
endif

auto_features_opt = get_option('auto_features')
ssl_opt = get_option('ssl')
if ssl_opt == 'auto' and auto_features_opt.disabled()
  ssl_opt = 'none'
endif

ssl_dep = dependency('', required: false)
if ssl_opt in ['auto', 'openssl']
  ssl_dep = dependency('openssl', version: '>= 1.1', required: ssl_opt == 'openssl')
  if ssl_dep.found()
    gkrellm_c_args += '-DHAVE_SSL'
    gkrellm_deps += ssl_dep
  endif
endif

if not ssl_dep.found() and ssl_opt in ['auto', 'gnutls']
  ssl_dep = dependency('gnutls', version: '>= 3.6', required: ssl_opt == 'gnutls')
  if ssl_dep.found()
    gkrellm_c_args += '-DHAVE_SSL'
    gkrellm_c_args += '-DHAVE_GNUTLS'
    gkrellm_deps += ssl_dep
  endif
endif

if ssl_opt == 'auto' and auto_features_opt.enabled() and not ssl_dep.found()
  error('No SSL library (OpenSSL/GnuTLS) found')
endif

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
else
  # Use X11 on Unix, on macOS it is optional (GTK may use either Quartz or X11)
  x11_opt = get_option('x11').enable_if(host_machine.system() != 'darwin')
  x11_dep = dependency('x11', required: x11_opt)
  cairo_xlib_dep = dependency('cairo-xlib', required: x11_opt)
  ice_dep = dependency('ice', required: x11_opt)
  sm_dep = dependency('sm', required: x11_opt)
  if x11_dep.found()
    gkrellm_sources += 'winops-x11.c'
    gkrellm_deps += [
      cairo_xlib_dep,
      ice_dep,
      sm_dep,
      x11_dep,
    ]
  else
    gkrellm_sources += 'winops-gtk-mac.c'
  endif
endif

gkrellm_version_file = configure_file(
  configuration: gkrellm_version_config,
  input: 'gkrellm-version.h.in',
  output: 'gkrellm-version.h',
)
gkrellm_deps += declare_dependency(sources: gkrellm_version_file)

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
  requires: gtk3_dep,
)