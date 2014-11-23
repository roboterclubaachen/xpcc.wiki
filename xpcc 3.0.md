This is a preliminary draft for xpcc 3.0.

## Coding Conventions

- [ ] Remove a whole lot of trailing whitespace.
- [ ] Replace **all** old license headers, also in python filesdd
- [ ] replace Windows new lines (`find . -type f -exec dos2unix {} \;`)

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

- [ ] `/src/xpcc/architecture/peripheral` ~> `/src/xpcc/architecture/interface`
- [ ] `/src/xpcc/architecture/platform/peripheral` ~> `/src/xpcc/architecture/platform/driver`
- [ ] `/src/xpcc/architecture/platform/core` ~> `/src/xpcc/architecture/platform/driver/core`

- [ ] `/src/xpcc/communication/can/canusb*` ~> `/src/xpcc/architecture/platform/driver/can/canusb*`

- [ ] Move the driver from `/src/xpcc/architecture/platform/hosted` into `/src/xpcc/architecture/platform/driver`.

- [ ] Rename all `software` folders inside drivers to `generic`.

### Device Files

- [ ] `/src/xpcc/architecture/platform/xml` ~> `/src/xpcc/architecture/platform/devices`

- [ ] `<device platform=... family=... name=... pin_id=... size_id=...>` ~>
`<device platform=... family=... name=... pin-id=... size-id=...>`

Create device files for hosted:
- [ ] linux.xml
- [ ] osx.xml
- [ ] windows.xml (?)

### Graveyard

Move unsupported or broken code to xpcc-graveyard.git repository, with the same folder structure.
This way, the old code remains "available", but does not interfere with the new APIs.