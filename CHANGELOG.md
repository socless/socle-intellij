# Changelog

Notable changes to Socle for IntelliJ IDEA, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, with
[Semantic Versioning](https://semver.org/). Each release names the Socle
release whose language server it bundles.

## [Unreleased]

## [0.5.1] - 2026-12-12

Bundles the language server of Socle 0.31.0.

### Fixed

- A project built with Mill 1.4 works again: the server read Mill 1.4's paths as wrong ones and
  could not find the test classpath.

## [0.5.0] - 2026-11-14

Bundles the language server of Socle 0.30.0.

### Added

- The Classes tab of the tool window, after Hierarchy: the design's modules by Scala class (user
  classes first, then library classes), then by parameterization (the modules built with the same
  arguments, `?` when some value could not be read), then their instances; selecting an instance
  shows it in the schematic, as a Hierarchy row does. The bundled server of Socle 0.30.0 sends the
  class view; a server jar older than that set in the settings sends none (the tab says how to get
  one).

### Changed

- The bundled server, from Socle 0.30.0: `socle-state` carries the class view the Classes tab
  shows.

## [0.4.0] - 2026-11-14

Bundles the language server of Socle 0.29.0.

### Changed

- The bundled server, from Socle 0.28.0: a CHIRRTL statement the parser does not know or cannot
  read is counted in the design's warnings instead of being dropped, View design warns when the
  test uses a Chisel other than the tested 7.16, and selecting or hovering `io.a` or `core1` no
  longer lights `io.ab` or `core10`.
- The bundled server, from Socle 0.29.0: the Details view gives every module constructor argument
  its value (`nCores = 2`), not only those of `val` parameters (the others read `<unreadable>`).

## [0.3.0] - 2026-11-11

Bundles the language server of Socle 0.27.0.

### Added

- The Hierarchy view shows generator copies as the schematic folds them: one `<name> × <n>` row,
  which selects the folded box in the schematic and lists the copies under it. The Details view
  of a folded box gives its copy count. Needs the language server of Socle 0.27.0 or later (an
  older one sends no fold groups: every copy is a row).

## [0.2.0] - 2026-11-10

Bundles the language server of Socle 0.26.0.

### Added

- The Firtool options setting (`firtoolOpts`, default `-preserve-values=named`): the firtool
  options Simulate compiles the design with, so the ports and instances firtool would remove are
  in the trace. Empty turns it off. A server older than Socle 0.26.0 ignores it.

### Changed

- The bundled server, from Socle 0.26.0: Simulate keeps the names firtool would remove
  (Firtool options).

## [0.1.3] - 2026-11-10

Bundles the language server of Socle 0.25.2.

### Changed

- The bundled server, from Socle 0.25.2: View design and Simulate run on the test module's own
  JDK when it pins one, a `test` module that is not a `TestModule` keeps its fork settings,
  FunSuite tests inside a `def` get their lens, and a project opened above or below its
  `build.mill` works. Waveforms of a design whose top `io` bundle is empty follow the
  schematic, and a keyboard click after a pan is no longer swallowed.

## [0.1.2] - 2026-11-10

Bundles the language server of Socle 0.25.1.

### Changed

- The bundled server, from Socle 0.25.1: the design panel fits a narrow editor split, with no
  scrollbars around the page.

## [0.1.1] - 2026-11-10

### Changed

- The plugin's logo fits the Platform's 40 x 40 frame, and the dark theme gets its own: the
  brand's symbol alone. Bundles the language server of Socle 0.25.0.
- The Marketplace page and the README show screenshots and an animation of the plugin, in dark
  and light.
- The Tools | Socle menu shows icons on Show Design Panel, Refresh Tests and Settings.

### Fixed

- `runIde` starts the language server: its sandbox now gets the server jar. `runIdeLocal` runs the
  plugin in an installed IDE, whose JCEF the design panel needs.

## [0.1.0] - 2026-11-06

### Added

- The first version: View design and Simulate on ChiselSim tests, the design panel beside the
  editor, the Socle tool window (Tests, Hierarchy, Details), the embedded Surfer tab and the Socle
  settings, at parity with Socle for VS Code. Bundles the language server of Socle 0.25.0.
  Needs IntelliJ IDEA 2026.2 or newer with the Scala plugin and LSP4IJ.
