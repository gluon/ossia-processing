# Changelog

Every notable change of this library. Format:
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions:
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2027-01-01

### Fixed

- Values that a client writes in one bundle reach the other clients in one bundle, in
  the order written. They came one by one. A parameter of several numbers (`vec2f`, a
  list) still travels alone, and cuts the bundle.
- A value that a client writes as JSON on the WebSocket follows the bounding mode of the
  parameter, as over OSC. It was taken out of range.
- On Linux, a sketch that had run for long on a busy computer could take seconds to
  close.

### Changed

- A client that does not read OSC bundles no longer gets the values another client
  writes together.
- `OscQueryMirror` no longer asks a device for the values of a parameter that can only
  be written: there are none to send.
- libossia 2.1.0+prism.30.

## [0.1.2] - 2026-12-30

### Fixed

- A sketch no longer crashes when it takes a parameter away with
  `removeParameter()` while a client writes to it.
- On Windows, a second sketch given a port already taken seemed to start, though no
  client reached it. It is refused, as on macOS and Linux.

### Changed

- libossia 2.1.0+prism.28.

## [0.1.1] - 2026-12-29

Nothing changes in what the library does.

### Added

- The reference of the Java classes, in `reference/index.html`.
- The sources of the Java classes, in `src/`.
- `ossia.pdex`, which Processing opens to install the library.

## [0.1.0] - 2026-12-29

The first version.

### Added

- The parameters of a sketch over OSCQuery, from the Java bindings of libossia, in
  one library for macOS, Windows and Linux.
- Three examples: **Circle**, **Shape** and **Faders**, with a panel of faders,
  buttons and an XY pad to copy into a sketch.
