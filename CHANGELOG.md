# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

## [1.0.2] - 2026-12-11
### Security
- Move the Docker image to Node 24 and apply Alpine package updates at build time, because Node 20 is end of life and its image no longer gets OpenSSL fixes.

## [1.0.1] - 2026-12-10
### Security
- Update `ws` to close a memory-exhaustion denial of service in the Discord gateway connection library.
