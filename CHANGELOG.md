# Changelog

## [2.1.0] - 2026-12-14

### Added

- Use `layout = { titleBar = {} }` to size the Header to its Title Bar without
  declaring a separate height. The default height is 21 in Modern and 24 in Flat.

### Changed

- Flat windows use 8 UI units of outer padding on every edge and default to
  4 units between Header, Body and Footer, matching toolbar control spacing.
- Modern windows default to 4 units on each side of the visible background
  and 6 above and below the inset, accounting for portrait visibility.
  Header and Footer gaps default to 6. Explicit padding and gaps still win.

### Upgrade Notes

- Use LibStub MINOR 3 within the existing `LibYvSkins-1.0` API family.
- Omit padding and section gaps to inherit the skin defaults. Set `gap = 0`
  on a Header or Footer to keep it flush with the Body.

## [2.0.0] - 2026-10-29

### Added

- Add explicit `context:StyleSettingsTab` for existing LMS tabs. Modern uses the
  LMS header appearance; Flat supplies the context's accent and font styling.
  Live skin changes preserve LMS selection, callbacks, navigation and geometry.
  Neither library gains a mandatory dependency on the other.

### Removed

- Remove `CreateTab`'s `tabStyle = "header"` option, its renderer and bundled
  header artwork. Create header tabs with `LibModernSettings:CreateTab` and
  optionally style them with `context:StyleSettingsTab`. This is a breaking
  API change; ordinary tertiary tabs remain supported without LMS.

### Upgrade Notes

- Deliberately retain the `LibYvSkins-1.0` API family with LibStub MINOR 2.
  This release withdraws the header-tab option from that family without a
  compatibility implementation. Other consumers keep their existing embed path
  and LibStub lookup.
- Migrate every header-tab caller to LMS 1.12.0 or newer before loading it
  alongside this release: LibStub selects one implementation for all consumers
  of this family. Call `SetSelected` on the LMS button instead of a skin handle.
