# traverture Changelog

## Unreleased

### Added

### Changed

### Fixed

### Removed

____
## [8.2.0] - 2026-12-04
### Changed

- Updated engine to v7.2.0
  - Added support for Finnish

## [8.1.0] - 2026-11-21
### Changed

- Updated engine to v7.1.0
  - Updated some Bible book names

## [8.0.0] - 2026-11-18
### Changed

- Updated engine to v7.0.0
  - Smoother co-existence with in(REF)ens
- Various fixes and improvements

## [7.3.0] - 2026-10-31
### Fixed

- Don't store the same scripture in navigation history

## [7.2.0] - 2026-10-25
### Added

- Added notification if insert citation fails

### Changed

- Updated engine to v5.1.0
- Performance optimizations
  - Regex
  - Menus
  - ASL cache
  - Citations
  - Search box refresh
  - Avoid full-file read for language property

### Fixed

- Various fixes
  - Cross-reference pop-over layout
  - Sidebar layout
  - Back and forward arrows on mobile
  - Language chage propagation
  - Refresh on language change
  - Protect frontmatter from reformat
  - Escape HTML

### Removed

- Cleaned up dead code

## [7.1.1] - 2026-10-20
### Changed
- Updated engine to v5.0.0
  - Various tweaks and improvements

### Fixed

- Fixed parsing inside bullets
- Fixed study note scripture title format

## [7.0.2] - 2026-10-18
### Changed
- Updated engine to v5.0.0
  - Various tweaks and improvements

## [6.3.0] - 2026-10-16
### Added

- Added font size control on side panel

### Fixed

- Fixed links on headings

## [6.2.3] - 2026-10-14
### Changed
- Updated engine to v4.1.1
  - Update singular variants of Psalms for display

## [6.2.2] - 2026-10-14
### Changed
- Updated engine to v4.1.0
  - Update singular/plural variants of Psalms in different languages for better detection

## [6.2.1] - 2026-10-14
### Changed

- Check if in(REF)ens is enabled
- Updated engine to v4.0.0
  - Avoid potential conflicts with in(REF)ens (e.g. `re 22` being linked by both)

## [6.1.1] - 2026-10-12
### Changed

- **Transition from modal to sidebar**
- Various fixes and improvements

## [5.1.1] - 2026-10-08
### Changed

- Adapt to **declarative settings API**

## [5.0.1] - 2026-10-04
### Added

- Handle `language` frontmatter property over-ride

### Changed

- Various minor tweaks/improvements

## [4.0.3] - 2026-09-22
### Changed

- Added link to new plugin

## [4.0.2] - 2026-09-21
### Changed

- Updated engine to v3.3.1
  - Refined custom variants

## [4.0.0] - 2026-09-16
### Added

- Added option to **set link color** (in Settings)

## [3.9.2] - 2026-09-16
### Changed

- Adjustments to silence linter warnings

## [3.9.0] - 2026-09-15
### Changed

- Updated engine to v3.3.0
  - fixes for text with emojis

## [3.8.1] - 2026-09-02
### Changed

- Updated engine to v3.2.0

## [3.8.0] - 2026-09-01
### Changed

- Engine tweaks/improvements

## [3.7.3] - 2026-08-24
### Changed

- Updated engine to v3
  - under-the-hood optimizations
- Performance optimizations
  - re-use engines
- Added TypeScript types to reduce unsafe warnings

## [3.6.0] - 2026-08-01
### Fixed

- Fixed settings panel in dark mode
- Fixed selections with forced references
- Fixed citation insertions for multiple references and forced references

## [3.5.1] - 2026-07-31
### Changed

- Minor cosmetic changes

## [3.5.0] - 2026-07-29
### Added

- `Ctrl/Cmd`+click opens references directly in *JW Library* (if installed)

### Changed

- Updated engine with better rejection of false-positives

## [3.4.0] - 2026-07-24
### Changed

- Note metadata is excluded from document parsing

## [3.3.2] - 2026-07-19
### Fixed

- Fix Original column display

## [3.3.1] - 2026-07-18
### Fixed

- Fixed issue with clicking just before/after a reference

## [3.3.0] - 2026-07-18
### Fixed

- Fixed issue with callout icons

## [3.2.3] - 2026-07-16
### Added

- Added support for Cebuano, Estonian, Haitian Creole, Hungarian, Romanian, and Tagalog

## 3.1.2 - 2026-07-13
### Added

- Added **ASL** as output language, with links to videos

### Changed

- Added source and output language options to View mode right-click menu

## 3.0.2 - 2026-07-03

- **Major release**
  - Includes **auto-linking** in both Edit and View modes
    - `{{` `}}` delimeters are only used for *forced* detection of scriptures that would otherwise not be auto-detected (see README)
  - Many fixes and improvements

## 2.0.2 - 2026-06-25

### Added

- Implemented study notes pane and tooltips for cross-references/footnotes

### Fixed

- Various fixes for Edit/View mode linking

### Removed

- Removed clear cache preference
  - the verse cache expires automatically after 1 hour and is cleared on Obsidian exit, so no need for a manual trigger

## 1.2.1 - 2026-06-24
### Added

- Added **right-click in View mode** (Parse selection/document)
- Added **link previews in Edit mode**

### Changed

- Allow unchecking all but last column
- Rename "LIST" to "REFS" - to quickly enable only the 4 columns with references

## 1.1.0 - 2026-06-23
### Changed

- Clean up for official release

## 1.0.6 - 2026-06-23
### Changed

- Add [SECURITY (and Privacy)](https://github.com/erykjj/traverture?tab=security-ov-file#) info page to allay concerns about warnings in on Obsidian Community plugin repo

## 1.0.5 - 2026-06-22
### Changed

- Simplify CSS to reduce false-positive warnings

## 1.0.4 - 2026-06-22
### Changed

- Various minor fixes to pass review

## 1.0.0 - 2026-06-22

- Initial Obidian Community release

____
[8.2.0]:https://github.com/erykjj/traverture/releases/tag/8.2.0
[8.1.0]:https://github.com/erykjj/traverture/releases/tag/8.1.0
[8.0.0]:https://github.com/erykjj/traverture/releases/tag/8.0.0
[7.3.0]:https://github.com/erykjj/traverture/releases/tag/7.3.0
[7.2.0]:https://github.com/erykjj/traverture/releases/tag/7.2.0
[7.1.1]:https://github.com/erykjj/traverture/releases/tag/7.1.1
[7.0.2]:https://github.com/erykjj/traverture/releases/tag/7.0.2
[6.3.0]:https://github.com/erykjj/traverture/releases/tag/6.3.0
[6.2.3]:https://github.com/erykjj/traverture/releases/tag/6.2.3
[6.2.2]:https://github.com/erykjj/traverture/releases/tag/6.2.2
[6.2.1]:https://github.com/erykjj/traverture/releases/tag/6.2.1
[6.1.1]:https://github.com/erykjj/traverture/releases/tag/6.1.1
[5.1.1]:https://github.com/erykjj/traverture/releases/tag/5.1.1
[5.0.1]:https://github.com/erykjj/traverture/releases/tag/5.0.1
[4.0.3]:https://github.com/erykjj/traverture/releases/tag/4.0.3
[4.0.2]:https://github.com/erykjj/traverture/releases/tag/4.0.2
[4.0.0]:https://github.com/erykjj/traverture/releases/tag/4.0.0
[3.9.2]:https://github.com/erykjj/traverture/releases/tag/3.9.2
[3.9.0]:https://github.com/erykjj/traverture/releases/tag/3.9.0
[3.8.1]:https://github.com/erykjj/traverture/releases/tag/3.8.1
[3.8.0]:https://github.com/erykjj/traverture/releases/tag/3.8.0
[3.7.3]:https://github.com/erykjj/traverture/releases/tag/3.7.3
[3.6.0]:https://github.com/erykjj/traverture/releases/tag/3.6.0
[3.5.1]:https://github.com/erykjj/traverture/releases/tag/3.5.1
[3.5.0]:https://github.com/erykjj/traverture/releases/tag/3.5.0
[3.4.0]:https://github.com/erykjj/traverture/releases/tag/3.4.0
[3.3.2]:https://github.com/erykjj/traverture/releases/tag/3.3.2
[3.3.1]:https://github.com/erykjj/traverture/releases/tag/3.3.1
[3.3.0]:https://github.com/erykjj/traverture/releases/tag/3.3.0
[3.2.3]:https://github.com/erykjj/traverture/releases/tag/3.2.3
