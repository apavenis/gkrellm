# SPDX-FileCopyrightText: 2025 Stefan Gehn <stefan+gkrellm@srcbox.net>
# SPDX-License-Identifier: CC0-1.0

# gkrellm client data files
if get_option('build-client') and (host_machine.system() != 'windows')
  install_man('gkrellm.1')

  install_data(
    'gkrellm.desktop',
    install_dir: get_option('datadir') / 'applications',
  )

  icon_sizes = ['16', '24', '32', '48', '64']
  icon_theme_dir = get_option('prefix') / get_option('datadir') / 'icons' / 'hicolor'
  foreach size : icon_sizes
    install_data(
      'icons' / size / 'gkrellm.png',
      install_dir: icon_theme_dir / '@0@x@0@'.format(size) / 'apps',
    )
  endforeach

  install_data(
    'net.srcbox.gkrellm.GKrellM.metainfo.xml',
    install_dir: get_option('datadir') / 'metainfo',
  )
endif

# gkrellmd server data files
if get_option('build-server')
  install_data(
    'gkrellmd.conf',
    install_dir: get_option('sysconfdir'),
  )

  if host_machine.system() != 'windows'
    install_man('gkrellmd.1')
  endif

  systemd_opt = get_option('systemd').disable_auto_if(host_machine.system() != 'linux')
  if systemd_opt.allowed()
    configure_file(
      input: 'gkrellmd.service.in',
      output: 'gkrellmd.service',
      configuration: {
        'SINSTALLDIR': get_option('prefix') / get_option('bindir'),
      },
      install: true,
      install_dir: get_option('systemd-unit-dir'),
    )
  endif
endif