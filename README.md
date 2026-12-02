# Tiny Spreadsheet

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
[![License: 0BSD](https://img.shields.io/badge/License-0BSD-brightgreen.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22-green)](https://nodejs.org)

## Malformed formulas

A formula that fails to parse (e.g. `=1+`, `=SUM(`) answers `#NAME?` for that cell instead of aborting the run; the other cells still evaluate.

