[![Build Status](https://github.com/pqrs-org/cpp-osx-cg_event/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-cg_event/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-cg_event/blob/main/LICENSE.md)

# cpp-osx-cg_event

Utilities of `CGEvent`.

## Requirements

cpp-osx-cg_event depends the following classes.

- [pqrs::cf::cf_ptr](https://github.com/pqrs-org/cpp-cf-cf_ptr).
- [pqrs::hid](https://github.com/pqrs-org/cpp-hid).
- [pqrs::osx::iokit_types](https://github.com/pqrs-org/cpp-osx-iokit_types).
- [ethernal](https://github.com/mapbox/eternal).
- [type_safe](https://github.com/foonathan/type_safe).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

If you use this library, also configure your project as follows:

- Add `src/pqrs/osx/cg_event/PQRSOSXCGEventImpl.swift`
- Add `include/pqrs/osx/cg_event/impl/Bridging-Header.h` as Bridging Header

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
