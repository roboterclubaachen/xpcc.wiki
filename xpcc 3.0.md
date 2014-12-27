This is a preliminary draft for xpcc 3.0.

## Coding Conventions

- [ ] Remove a whole lot of trailing whitespace.
- [ ] Replace **all** old license headers, also in python files
- [ ] replace Windows new lines (`find . -type f -exec dos2unix {} \;`)

## Features

- [ ] generate Linkerscripts per Jinja2 template as well (for ARM targets only)
- [ ] formalize transport layer interfaces like in `driver/bus`
- [ ] Library builder (@dergraaf)

## File structure

A list of stuff that needs to be moved, renamed, added or deleted:

### Tests

- [ ] `/tests` ~> `tests/integration` or delete
- [ ] `/examples` ~> `tests/integration`
- [ ] `/release/tests` ~> `/tests/compilation`

Create new examples from scratch in `/examples`.

### Architecture

- [ ] `/src/xpcc/architecture/generated_platform_*` ~> outside of xpcc (with library builder)

- [ ] `/src/xpcc/architecture/*.hpp.in` ~> `/templates`

- [x] `/src/xpcc/architecture/peripheral` ~> `/src/xpcc/architecture/interface`
- [x] `/src/xpcc/architecture/platform/peripheral` ~> `/src/xpcc/architecture/platform/driver`
- [x] `/src/xpcc/architecture/platform/core` ~> `/src/xpcc/architecture/platform/driver/core`

- [x] `/src/xpcc/communication/can/canusb*` ~> `/src/xpcc/architecture/platform/driver/can/canusb*`

- [x] Move the driver from `/src/xpcc/architecture/platform/hosted` into `/src/xpcc/architecture/platform/driver`.

- [x] Rename all `software` folders inside drivers to `generic`.

### Device Files

- [x] `/src/xpcc/architecture/platform/xml` ~> `/src/xpcc/architecture/platform/devices`

- [ ] `<device platform=... family=... name=... pin_id=... size_id=...>` ~>
`<device platform=... family=... name=... pin-id=... size-id=...>`

Create device files for hosted:
- [x] linux.xml
- [x] osx.xml
- [ ] windows.xml (?)

### Graveyard

Move unsupported or broken code to xpcc-graveyard.git repository, with the same folder structure.
This way, the old code remains "available", but does not interfere with the new APIs.