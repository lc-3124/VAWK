Visual Ansi Widget Kit
Static-flavored TUI framework

--------------------------------------------------------------------------------
VAWK

[Introduction]
English: README.txt
Chinese:  README_zhCN.txt

[Platform]
C++23 | License: GPL-3.0 | Platform: Linux | Status: WIP

[Documentation]
  DeepWiki: https://deepwiki.com/lc-3124/VAWK

--------------------------------------------------------------------------------
Overview

A zero-dependency C++23 TUI framework for Linux terminals, structured bottom-up
into three layers:

  - vaterm  terminal interaction
  - vatui   TUI behavior encapsulation
  - vawk    event and widget assembly system

The framework favors a low-overhead, static approach to indexing objects and
handling events.

Status: work in progress.

--------------------------------------------------------------------------------
Screenshots

  screenshot/20261013_144526.png
  screenshot/20261013_144534.png

--------------------------------------------------------------------------------
Project Structure

  VAWK/
  ├── include/        public headers
  ├── src/            implementations mirroring include/
  ├── demo/           each subdirectory is a standalone demo project
  ├── test/           test cases
  ├── lib/ build/     build artifacts
  ├── contrib/        Makefile CONVENTIONS.md LICENSE README.md logo.jpg

--------------------------------------------------------------------------------
Building

  make          library + all demos + header check
  make lib      lib/libvawk.a and libvawk.so
  make demo     all demos
  make test     tests
  make check    header syntax check
  make clean

--------------------------------------------------------------------------------
License

  GPL-3.0 License, see the LICENSE file for details.
