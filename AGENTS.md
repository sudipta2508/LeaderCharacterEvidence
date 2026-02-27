# AGENTS.md

## Cursor Cloud specific instructions

This repository (`LeaderCharacterEvidence`) is currently an empty/greenfield project. It contains no source code, dependencies, or application logic — only a `.gitkeep` placeholder file.

### Current state

- **No programming language, framework, or build system** has been chosen yet.
- **No dependencies** to install. The update script is a no-op.
- **No services** to start, no tests to run, no lint checks configured.

### When code is added

Once application code is committed, future agents should:

1. Re-assess the tech stack and update this file accordingly.
2. Add appropriate dependency install commands to the VM update script via `SetupVmEnvironment`.
3. Document any non-obvious startup/run caveats discovered during setup.
