---
name: bun
description: Guide for using the Bun all-in-one TypeScript toolkit.
---

"Bun" is an all-in-one TypeScript toolkit.
Bun is used through the shell command `bun`.
This project uses Bun for:

- package management
- test running

## Common Usage

- Add a new dependency: `bun add <package_name>`
- Add a new development-only dependency: `bun add --dev <package>`
- Evaluate a string as a script: `bun -e <script>`
  - Example: `bun -e "console.log('hello world')"` prints `hello world` to the console

