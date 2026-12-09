## 0.4.0 (2026-12-09)

- Make `GrapeEntityName` compatible with grape-oas (#41). Reading `entity_name` on a class that never set one now raises `NoMethodError` instead of `RuntimeError`, and returns `nil` on a subclass whose parent set one. `respond_to?(:entity_name)` is unchanged.
- Move the repository to the thatch-oss organization (#141)

## 0.3.0 (2026-09-14)

⚠️ This release is a BREAKING CHANGE. ⚠️

grape_sorbet now targets grape >= 4.0 and is no longer compatible with older grape versions.

- Update signatures for grape 4.0 (#98)
- Add the missing `head` routing shim (#99)
- Add a signature for `return_no_content` (#100)

## 0.2.0 (2026-06-30)

⚠️ This release is a BREAKING CHANGE. ⚠️

grape_sorbet now targets grape >= 3.3 and is no longer compatible with older grape versions.

- Update signatures for grape 3.3 (#61)

## 0.1.3 (2026-05-26)

- Fix endpoint compiler to respect API superclass (#44)

## 0.1.2 (2026-05-14)

- Bump dependencies and update GitHub Actions workflows (#37)

## 0.1.1 (2026-05-05)

- Bump dependencies and drop support for Ruby 3.2 (#36)

## 0.1.0 (2026-04-14)

⚠️ This release is a BREAKING CHANGE. ⚠️

grape_sorbet now targets grape >= 3.0 and is no longer compatible with grape 2.x.

- Compatibility with grape >= 3.0 (#35)
- Bump dependencies and regenerate RBIs (#34)

## 0.0.15 (2026-03-23)

- Bump Sorbet dependency to 0.6 (#32)
- Bump Tapioca dependency to 0.18 (#32)

## 0.0.14 (2025-03-03)

- Bump uri dependency to 1.0.3 (#20)

## 0.0.13 (2025-02-25)

- Bump dependencies and drop support for Ruby 3.1 (#19)

## 0.0.12 (2024-08-08)

- Upgrade compiler for Tapioca 0.16 (#14)
- Bump dependencies and update RBI signatures (#13)

## 0.0.11 (2024-07-15)

- Add support for `options` param in `params` type signature (#12)

## 0.0.10 (2024-07-15)

- Add missing `extend`s to `PrivateAPIInstance` (#11)

## 0.0.9 (2024-07-15)

- Entity name setter method (#10)

## 0.0.8 (2024-07-12)

- Improve types for `rescue_from` (#8)

## 0.0.7 (2024-07-03)

- Add signatures for `error!` and a few other methods (#6)

## 0.0.6 (2024-06-25)

- Add support for `rescue_from` (#5)

## 0.0.5 (2024-06-24)

- Ignore anonymous helpers (#4)

## 0.0.4 (2024-06-24)

- Update `grape.rbi` (#3)

## 0.0.3 (2024-06-05)

- Better support for callbacks (#2)

## 0.0.2 (2024-06-05)

- Added support for callbacks (`before`, `after`, etc.) (#1)

## 0.0.1 (2024-06-04)

- First release
