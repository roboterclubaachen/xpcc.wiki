A list of stuff that needs to be moved/renamed:

### Tests

- `/tests` ~> `tests/integration` or delete
- `/examples` ~> `tests/integration`
- `/release/tests` ~> `/tests/compilation`

### Architecture

- `/src/xpcc/architecture/generated_platform_*` ~> outside of xpcc (with library builder)

- `/src/xpcc/architecture/*hpp.in` ~> `/templates`

- `/src/xpcc/architecture/peripheral` ~> `/src/xpcc/architecture/interface`
- `/src/xpcc/architecture/platform/peripheral` ~> `/src/xpcc/architecture/platform/driver`
- `/src/xpcc/architecture/platform/core` ~> `/src/xpcc/architecture/platform/driver/core`

- `/src/xpcc/architecture/platform/xml` ~> `/src/xpcc/architecture/platform/devices`