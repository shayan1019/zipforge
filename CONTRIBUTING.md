# Contributing to ZipForge

ZipForge is an open-source archive manager built with Tauri, Rust, React and 7-Zip. Small, focused contributions and reproducible bug reports are welcome.

## Getting started

Read the [README](README.md), especially the platform prerequisites and build-from-source instructions. Check [existing issues](https://github.com/shayan1019/zipforge/issues) before opening a new one. For a larger change, discuss the intended behavior in an issue first.

## Reporting bugs

Include the ZipForge version, operating system, archive format, expected behavior, actual behavior and minimal reproduction steps. Use synthetic or non-sensitive files when possible. Never upload archive passwords, credentials or private archive contents. For a security vulnerability, avoid posting exploit details or secrets publicly; request a private reporting channel.

## Development

Follow the platform-specific engine fetch and dependency setup in the README, then run `npm run tauri dev`. Keep the engine version and license notices intact. Test the behavior on the platform you can actually access. Check extraction, creation, cancellation and error handling with disposable sample archives; do not use valuable or sensitive files for destructive tests.

## Pull requests

Keep each PR focused, describe why the change is needed, list the exact checks performed, and include screenshots for visible UI changes. State which platforms were tested and which were not. Preserve archive-path validation, overwrite handling and password privacy. Do not commit generated binaries, archives, credentials or personal files. Keep changes compatible with the existing license and third-party notices.

Thank you for helping improve ZipForge.
