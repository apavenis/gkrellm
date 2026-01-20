# SPDX-FileCopyrightText: 2025-2026 Stefan Gehn <stefan+gkrellm@srcbox.net>
# SPDX-License-Identifier: CC0-1.0

project(
  'gkrellm',
  'c',
  version: '2.5.1',
  license: 'GPL-3.0-or-later',
  meson_version: '>= 1.1.0',
  default_options: [
    'c_std=gnu99',
    'buildtype=debugoptimized',
    'warning_level=1',
  ],
)

cc = meson.get_compiler('c')
pkg = import('pkgconfig')
windows = import('windows')

gkrellm_version = meson.project_version().split('.')
gkrellm_version_config = {
  'GKRELLM_VERSION': meson.project_version(),
  'GKRELLM_VERSION_MAJOR': gkrellm_version[0].to_int(),
  'GKRELLM_VERSION_MINOR': gkrellm_version[1].to_int(),
  'GKRELLM_VERSION_PATCH': gkrellm_version[2].to_int(),
}

# shared compiler flags
project_cflags = []

glib_dep = dependency('glib-2.0', version: '>= 2.32')
gmodule_dep = dependency('gmodule-2.0', version: '>= 2.32')
gthread_dep = dependency('gthread-2.0', version: '>= 2.32')

# lmsensors option
lmsensors_opt = get_option('lmsensors').disable_auto_if(host_machine.system() != 'linux')
lmsensors_dep = cc.find_library(
  'sensors',
  has_headers: ['sensors/sensors.h'],
  required: lmsensors_opt,
)
if lmsensors_dep.found()
  project_cflags += '-DHAVE_LIBSENSORS'
endif

# nls option
intl_dep = dependency('intl', required: get_option('nls'))
if intl_dep.found()
  localedir = get_option('prefix') / get_option('localedir')
  project_cflags += [
    '-DENABLE_NLS',
    '-DLOCALEDIR="@0@"'.format(localedir),
  ]
endif

systemd_opt = get_option('systemd').disable_auto_if(host_machine.system() != 'linux')
libsystemd_dep = dependency('libsystemd', required: systemd_opt)
if libsystemd_dep.found()
  project_cflags += '-DHAVE_LIBSYSTEMD'
endif

project_cflags_check = [
  '-Wformat-security',
  '-Wformat-y2k',
  '-Wformat',
  '-Wmissing-declarations',
  '-Wshadow',
  '-Wundef',
  '-Wno-error=deprecated-declarations',
  '-Wno-missing-field-initializers',
  '-Wno-unused-parameter',
]

# dependencies shared between gkrellmd and gkrellm
common_deps = [
  glib_dep,
  gmodule_dep,
  gthread_dep,
  intl_dep,
  lmsensors_dep,
  libsystemd_dep,
]

# linker args shared between gkrellmd and gkrellm
project_link_args = []

if host_machine.system() == 'darwin'
  common_deps += [
    dependency('appleframeworks', modules: 'CoreFoundation'),
    dependency('appleframeworks', modules: 'IOKit'),
  ]
elif host_machine.system() == 'freebsd'
  common_deps += [
    cc.find_library('devstat'),
  ]
elif host_machine.system() == 'sunos'
  common_deps += [
    cc.find_library('devinfo'),
    cc.find_library('kstat'),
    cc.find_library('kvm'),
    cc.find_library('nsl'),
    cc.find_library('socket'),
  ]
elif host_machine.system() == 'windows'
  project_cflags += [
    '-DPSAPI_VERSION=2',
    '-DWIN32_LEAN_AND_MEAN',
    '-DWINVER=0x0601',
    '-D_WIN32_WINNT=0x0601',
  ]

  common_deps += [
    cc.find_library('iphlpapi'),
    cc.find_library('netapi32'),
    cc.find_library('pdh'),
    cc.find_library('ws2_32'),
    cc.find_library('wtsapi32'),
  ]

  project_link_args += [
    '-Wl,-dynamicbase',
    '-Wl,-nxcompat',
  ]
endif

add_project_arguments(project_cflags, language: 'c')
add_project_arguments(cc.get_supported_arguments(project_cflags_check), language: 'c')
add_project_link_arguments(project_link_args, language: 'c')

subdir('data')
subdir('docs')
subdir('shared')

if get_option('build-client')
  if find_program('msgfmt', required: get_option('nls')).found()
    subdir('po')
  endif
  subdir('src')
endif

if get_option('build-server')
  subdir('server')
endif