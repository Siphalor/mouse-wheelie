# Changelog

All notable changes to this project will be documented in this file (starting with version 1.16.4).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.16.7] - 2026-12-12

### Fixed

- Update the config UI library to fix various issues:
  - Fix crash on Minecraft 26.4
  - Implement narration in the config screen
  - Proper arrow key navigation in the config screen

## [1.16.6] - 2026-12-09

### Fixed

- Fix scrolling not considering partial line scrolls, leading to a lot of issues on Minecraft 26.3+.  
  Scrolling will now accumulate until a full line (equivalent to 1 item) is reached.  
  (Fixed by updating the embedded Amecs Mouse Inputs library.)

## [1.16.5] - 2026-12-05

### Fixed

- Fixed refilling on dropping items (#301), thanks to noip.
- Fixed some issues where pick-block was triggering refills (#290, #300), thanks to noip.

## [1.16.4] - 2026-11-22

### Fixed

- Daemonize the thread of the `InteractionManager` to prevent crashes when exiting the game (#292).

[Unreleased]: https://github.com/Siphalor/mouse-wheelie/compare/1.16.7...HEAD
[1.16.7]: https://github.com/Siphalor/mouse-wheelie/compare/1.16.6...1.16.7
[1.16.6]: https://github.com/Siphalor/mouse-wheelie/compare/1.16.5...1.16.6
[1.16.5]: https://github.com/Siphalor/mouse-wheelie/compare/1.16.4...1.16.5
[1.16.4]: https://github.com/Siphalor/mouse-wheelie/compare/1.16.3...1.16.4
