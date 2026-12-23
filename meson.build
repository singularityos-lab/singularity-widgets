project('singularity-widgets', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

widget_datadir = get_option('datadir') / 'singularity' / 'widgets'

if get_option('legacy_vala')
  add_languages('vala', native: false)

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  widget_deps = [dependency('sit-1'), dependency('gee-0.8'), libsingularity_dep]
  widget_libdir = get_option('libdir') / 'singularity' / 'widgets'

  shared_module('singularity-builtin-widgets',
    ['legacy/builtin/clock_widget.vala'],
    dependencies: widget_deps,
    install: true,
    install_dir: widget_libdir
  )

  shared_module('singularity-calculator-widget',
    ['legacy/calculator/calculator_widget.vala'],
    dependencies: widget_deps,
    install: true,
    install_dir: widget_libdir
  )
endif

install_data('builtin/dev.sinty.builtin.clock.widget', install_dir: widget_datadir)
install_data('calculator/dev.sinty.calculator.basic.widget', install_dir: widget_datadir)
