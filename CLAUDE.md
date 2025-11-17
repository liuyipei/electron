# CLAUDE.md - AI Assistant Guide for Electron

> **Last Updated:** 2025-11-17
> **Electron Version:** 0.0.0-development
> **Chromium Version:** 144.0.7526.0
> **Node.js Version:** v24.11.0

This document provides comprehensive guidance for AI assistants working on the Electron codebase. It covers repository structure, development workflows, coding conventions, and best practices.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Testing Infrastructure](#testing-infrastructure)
5. [Code Style and Linting](#code-style-and-linting)
6. [Build System](#build-system)
7. [Git and Commit Conventions](#git-and-commit-conventions)
8. [API Development Patterns](#api-development-patterns)
9. [Security Considerations](#security-considerations)
10. [Common Pitfalls and Best Practices](#common-pitfalls-and-best-practices)

---

## Repository Overview

**Electron** is a framework for building cross-platform desktop applications using JavaScript, HTML, and CSS. It combines Chromium and Node.js into a single runtime.

### Key Facts

- **Language Mix:** C++ (shell/), TypeScript/JavaScript (lib/), Python (build scripts)
- **Build System:** GN (Generate Ninja) + Ninja (from Chromium)
- **Test Framework:** Mocha + Chai
- **License:** MIT
- **Main Branch:** `main`
- **Architecture:** Multi-process (following Chromium patterns)

### Project Scale

- ~200,000 lines of code
- 60+ API test files
- 70+ API documentation files
- 28 GitHub Actions workflows
- 18,474 lines of Chromium patches

---

## Codebase Structure

### Top-Level Directory Map

```
electron/
├── .github/              # GitHub workflows, issue templates, CODEOWNERS
├── .husky/               # Git hooks (pre-commit)
├── build/                # Build configuration (GN/Ninja rules)
├── buildflags/           # Feature flags for conditional compilation
├── chromium_src/         # Chromium source code overrides
├── default_app/          # Default app shown when no user app provided
├── docs/                 # Documentation (API, tutorials, development)
├── lib/                  # JavaScript/TypeScript API layer
├── npm/                  # NPM package installation logic
├── patches/              # Patches for Chromium, Node.js, V8, etc.
├── script/               # Development, build, test, and release scripts
├── shell/                # C++ native implementation
├── spec/                 # Test suite (Mocha + Chai)
└── typings/              # TypeScript type definitions
```

### Core Directories

#### 1. `shell/` - C++ Native Implementation

Organized by Chromium's multi-process architecture:

```
shell/
├── app/              # Entry point, main() function
├── browser/          # Main process implementation
│   ├── api/          # 43+ C++ API modules
│   ├── ui/           # Platform-specific UI (cocoa/, win/, gtk/, views/)
│   ├── net/          # Network code
│   ├── notifications/# Platform notifications
│   └── extensions/   # Chrome extensions support
├── renderer/         # Renderer process implementation
│   └── api/          # Renderer C++ APIs
├── common/           # Shared code between processes
│   ├── api/          # Common API implementations
│   ├── asar/         # ASAR archive support
│   └── gin_helper/   # V8/Gin binding helpers
├── services/         # Chromium services integration
└── utility/          # Utility process implementation
```

**File Naming Conventions:**
- API files: `electron_api_[module].cc` and `electron_api_[module].h`
- Platform-specific: `*_mac.mm`, `*_win.cc`, `*_linux.cc`

#### 2. `lib/` - JavaScript/TypeScript Layer

High-level API wrapping native bindings:

```
lib/
├── browser/          # Main process JavaScript (43 modules)
│   ├── api/          # app, BrowserWindow, dialog, Menu, etc.
│   └── rpc-server.ts # IPC server for remote calls
├── common/           # Shared code (nativeImage, shell)
│   └── api/
├── renderer/         # Renderer process (ipcRenderer, webFrame, etc.)
│   ├── api/
│   └── web-view/     # WebView tag implementation
├── sandboxed_renderer/  # Sandboxed renderer code
├── isolated_renderer/   # Isolated context renderer
├── preload_realm/    # Preload script realm
├── utility/          # Utility process code
└── worker/           # Web Worker support
```

**Module Loading:**
- Modules defined in `module-list.ts`
- Lazy-loaded using loader functions
- Access native bindings via `process._linkedBinding()`

#### 3. `spec/` - Test Suite

```
spec/
├── api-*-spec.ts     # 60+ API test files
├── chromium-spec.ts  # Chromium integration tests
├── fixtures/         # Test fixtures and helpers
│   ├── api/
│   ├── apps/         # Sample applications
│   ├── extensions/   # Extension test fixtures
│   └── native-addon/ # Native addon test modules
└── lib/              # Test helper utilities
    ├── spec-helpers.ts
    ├── window-helpers.ts
    └── net-helpers.ts
```

#### 4. `docs/` - Documentation

```
docs/
├── api/              # 70+ API markdown files
│   ├── app.md, browser-window.md, etc.
│   └── structures/   # API data structures
├── tutorial/         # 70+ tutorial guides
│   ├── tutorial-1-prerequisites.md
│   ├── security.md
│   ├── process-model.md
│   └── ...
├── development/      # Development documentation
│   ├── build-instructions-*.md
│   ├── coding-style.md
│   └── pull-requests.md
└── fiddles/          # Code examples for Electron Fiddle
```

#### 5. `build/` - Build Configuration

```
build/
├── args/             # GN build arguments
├── config/           # Build configuration
├── fuses/            # Electron fuses configuration
├── webpack/          # Webpack configs for JS bundling
├── asar.gni          # ASAR packaging rules
├── electron_paks.gni # Resource packs
├── js2c.gni          # JavaScript to C++ embedding
├── npm.gni           # NPM build integration
├── tsc.gni           # TypeScript compilation
└── webpack.gni       # Webpack integration
```

#### 6. `patches/` - Dependency Patches

```
patches/
├── chromium/         # 18,474 lines of patches
├── node/             # Node.js patches
├── v8/               # V8 engine patches
├── boringssl/        # BoringSSL patches
├── ffmpeg/           # FFmpeg patches
└── config.json       # Patch configuration
```

---

## Development Workflows

### Setting Up Development Environment

1. **Fork and Clone:**
   ```bash
   git clone git@github.com:username/electron.git
   cd electron
   git remote add upstream https://github.com/electron/electron.git
   git fetch upstream
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Build Electron:**
   - See platform-specific guides:
     - `docs/development/build-instructions-macos.md`
     - `docs/development/build-instructions-linux.md`
     - `docs/development/build-instructions-windows.md`

4. **Create Feature Branch:**
   ```bash
   git checkout -b my-feature -t upstream/main
   ```

### Common Commands

```bash
# Linting
npm run lint              # All linters
npm run lint:js          # JavaScript/TypeScript
npm run lint:cpp         # C++ code
npm run lint:docs        # Documentation

# Testing
npm test                 # Run all tests
npm run test             # Same as above
npm run test -match=menu # Run specific test

# Development
npm start                # Launch development build
npm run repl             # Interactive REPL

# Build (via GN/Ninja)
gn gen out/Testing
ninja -C out/Testing electron
```

### Making Changes

#### For API Changes:

1. **Modify C++ Implementation** (`shell/[process]/api/electron_api_[module].cc`)
2. **Update JavaScript wrapper** (`lib/[process]/api/[module].ts`)
3. **Add/update tests** (`spec/api-[module]-spec.ts`)
4. **Update documentation** (`docs/api/[module].md`)
5. **Update TypeScript definitions** (auto-generated)

#### For Bug Fixes:

1. **Identify the bug location** (use grep, glob, or read existing code)
2. **Write a failing test first** (TDD approach preferred)
3. **Fix the bug**
4. **Ensure all tests pass**
5. **Update documentation if needed**

---

## Testing Infrastructure

### Test Framework

- **Framework:** Mocha (BDD-style)
- **Assertions:** Chai (`expect`, `assert`)
- **Runner:** `script/spec-runner.js`

### Test File Structure

```typescript
import { expect } from 'chai';
import { BrowserWindow } from 'electron/main';

describe('moduleName', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  it('does something', async () => {
    const result = await someAsyncOperation();
    expect(result).to.equal(expected);
  });

  // Platform-specific test
  ifit(process.platform === 'darwin')('runs only on macOS', () => {
    // macOS-specific test
  });
});
```

### Test Helpers

- `spec/lib/spec-helpers.ts` - Platform detection, async helpers
- `spec/lib/window-helpers.ts` - `closeWindow()`, `waitUntil()`
- `spec/lib/net-helpers.ts` - Network testing utilities

### Platform-Specific Testing

```typescript
// Conditional describe
ifdescribe(condition)('test suite', () => { ... });

// Conditional it
ifit(condition)('test case', () => { ... });

// Skip on platform
it('test case', async function () {
  if (process.platform === 'win32') this.skip();
  // test code
});
```

### Best Practices for Tests

1. **Always clean up resources** (close windows, clear state)
2. **Use `async/await`** for asynchronous operations
3. **Test across all platforms** when possible
4. **Use fixtures** from `spec/fixtures/` for test data
5. **Name tests descriptively** - test name should explain what's being tested
6. **Group related tests** using `describe()` blocks

---

## Code Style and Linting

### JavaScript/TypeScript Style

**Standard:** [JavaScript Standard Style](https://standardjs.com/) with modifications

**Key Rules:**
- **Semicolons required** (differs from standard)
- **No `var`** - use `const` or `let`
- **Prefer `const`** for values that don't change
- **Use arrow functions** instead of `function () {}`
- **Template literals** instead of string concatenation
- **Import ordering enforced** (see ESLint config)

**Import Order:**
1. `@electron/internal/*` imports
2. `@electron/*` imports
3. `electron` imports
4. External packages
5. Built-in Node modules
6. Local modules (relative paths)

**Example:**
```typescript
import { app } from '@electron/internal/browser/api/app';
import { EventEmitter } from '@electron/internal/common/event-emitter';

import { BrowserWindow } from 'electron/main';

import * as path from 'path';

import { LocalModule } from './local-module';
```

### C++ Style

**Standard:** [Chromium C++ Style Guide](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/styleguide/styleguide.md)

**Key Points:**
- Formatted with `clang-format`
- Header guards: `ELECTRON_SHELL_[PATH]_[FILE]_H_`
- Use Chromium abstractions (see [Important Abstractions](https://www.chromium.org/developers/coding-style/important-abstractions-and-data-structures))
- Scoped types that auto-release memory
- Platform-specific code in separate files

### Python Style

- **Standard:** PEP 8
- **Version:** Python 3.9+
- **Used for:** Build scripts

### Documentation Style

- **Format:** [remark](https://github.com/remarkjs/remark) markdown
- **Linting:** `npm run lint:docs`
- **Include code examples** in API documentation
- **Follow existing structure** in `docs/api/`

### File Naming Conventions

1. **JavaScript/TypeScript:**
   - Use kebab-case: `file-name.ts` (not `file_name.ts`)
   - Test files: `api-[module]-spec.ts`

2. **C++ Files:**
   - API headers: `electron_api_[module].h`
   - API implementation: `electron_api_[module].cc`
   - Platform-specific: `*_mac.mm`, `*_win.cc`, `*_linux.cc`

3. **Documentation:**
   - API docs: `[module].md` in `docs/api/`
   - Tutorials: descriptive names in `docs/tutorial/`

### Naming Things

**Follow Node.js/Electron capitalization:**
- **Classes:** `PascalCase` (e.g., `BrowserWindow`)
- **Modules (set of APIs):** `camelCase` (e.g., `globalShortcut`)
- **Properties:** `mixedCase` (e.g., `win.webContents`)

**Prefer getters/setters:**
- ✅ `.getText()` and `.setText(text)`
- ❌ `.text([text])` (jQuery-style)

---

## Build System

### GN (Generate Ninja)

Electron uses Chromium's GN build system:

**Main Files:**
- `BUILD.gn` - Main build file (800+ lines)
- `filenames.gni` - Source file lists (808 lines)
- `filenames.auto.gni` - Auto-generated source lists
- `DEPS` - Dependency management (gclient format)

**Build Targets:**
- Main executable: `electron`
- Tests: Various test binaries
- Resources: PAK files, ASAR archives

### TypeScript Compilation

**Configuration:**
- `tsconfig.json` - Base configuration
- `tsconfig.electron.json` - Main Electron code
- `tsconfig.spec.json` - Test code
- `tsconfig.script.json` - Build scripts

**Compiler Options:**
- Target: ES2020
- Module: CommonJS
- Strict mode: Enabled
- Path mapping: `@electron/internal/*` → `lib/*`

### Webpack Configuration

Multiple webpack configs for different contexts:
- `webpack.config.browser.js` - Main process
- `webpack.config.renderer.js` - Renderer process
- `webpack.config.sandboxed_renderer.js` - Sandboxed renderer
- `webpack.config.isolated_renderer.js` - Isolated renderer
- `webpack.config.worker.js` - Web Workers
- `webpack.config.utility.js` - Utility process

All extend `webpack.config.base.js`.

### Build Integration

The build process:
1. TypeScript compiled to JavaScript
2. JavaScript bundled with Webpack
3. Bundled code packaged into ASAR
4. Native modules compiled
5. Resources packaged into PAK files
6. Final binary assembled

---

## Git and Commit Conventions

### Commit Signing

**REQUIRED:** All commits must be signed.
- See: [GitHub's commit signing documentation](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)

### Commit Message Format

**Use Semantic Commit Messages** ([Conventional Commits](https://conventionalcommits.org/)):

```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `fix:` - Bug fix
- `feat:` - New feature
- `docs:` - Documentation changes
- `test:` - Adding/correcting tests
- `build:` - Build system changes
- `ci:` - CI configuration changes
- `perf:` - Performance improvements
- `refactor:` - Code refactoring
- `style:` - Code style changes (linting)

**Examples:**
```
fix: don't overwrite prevent_default if default wasn't prevented

feat: add app.isPackaged() method

docs: app.isDefaultProtocolClient is now available on Linux
```

**Rules:**
1. First line ≤ 50 characters (max 72)
2. All lowercase except proper nouns, acronyms, code references
3. Second line blank
4. Wrap body at 72 columns
5. Breaking changes: Include `BREAKING CHANGE:` in footer

### Branch Workflow

1. **Branch from `main`:**
   ```bash
   git checkout -b my-feature -t upstream/main
   ```

2. **Keep branch updated:**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

3. **Push to fork:**
   ```bash
   git push origin my-feature
   ```

### Pull Request Process

1. **Run tests and linting** before opening PR
2. **Fill out PR template** completely
3. **Ensure CI passes** (all platforms)
4. **Request review** from relevant code owners
5. **Address feedback** promptly
6. **Commits will be squashed** when merged

### Pre-commit Hooks

Automated via lint-staged:
- JavaScript/TypeScript: ESLint with auto-fix
- C++: clang-format
- Python: Auto-fix
- GN files: Format and check
- Markdown: Docs lint
- Patches: Validation
- Auto-generate: `filenames.auto.gni`

---

## API Development Patterns

### Standard API Pattern

Each Electron API follows a consistent four-part pattern:

#### 1. C++ Native Implementation

**Location:** `shell/[process]/api/electron_api_[module].cc`

```cpp
// electron_api_app.cc
namespace electron::api {

class App : public gin::Wrappable<App>,
            public gin_helper::EventEmitterMixin<App> {
 public:
  static v8::Local<v8::Value> Create(v8::Isolate* isolate);

  // API methods
  void Quit();
  std::string GetName();
  void SetName(const std::string& name);

  // gin::Wrappable
  static gin::WrapperInfo kWrapperInfo;
  gin::ObjectTemplateBuilder GetObjectTemplateBuilder(
      v8::Isolate* isolate) override;
  const char* GetTypeName() override;

 private:
  App();
  ~App() override;
};

}  // namespace electron::api
```

**Key Points:**
- Inherit from `gin::Wrappable` for V8 binding
- Use `gin_helper::EventEmitterMixin` for events
- Implement `GetObjectTemplateBuilder()` to expose methods
- Use Chromium types and patterns

#### 2. JavaScript Wrapper

**Location:** `lib/[process]/api/[module].ts`

```typescript
import { EventEmitter } from 'events';

const binding = process._linkedBinding('electron_browser_app');

class App extends EventEmitter {
  quit(): void {
    binding.quit();
  }

  getName(): string {
    return binding.getName();
  }

  setName(name: string): void {
    binding.setName(name);
  }
}

export default new App();
```

**Key Points:**
- Extend `EventEmitter` for event support
- Access native via `process._linkedBinding()`
- Add JavaScript-friendly wrappers
- Export singleton or constructor

#### 3. Module Registration

**Location:** `lib/[process]/module-list.ts`

```typescript
export const browserModuleList = [
  { name: 'app', loader: () => require('./api/app') },
  // ... other modules
];
```

**Lazy Loading:** Modules loaded only when first accessed.

#### 4. Documentation

**Location:** `docs/api/[module].md`

```markdown
# app

> Control your application's event lifecycle.

Process: [Main](../glossary.md#main-process)

## Methods

### `app.quit()`

Try to close all windows. The `before-quit` event will be emitted first.

## Events

### Event: 'will-quit'

Emitted when all windows have been closed and the application will quit.
```

#### 5. Tests

**Location:** `spec/api-[module]-spec.ts`

```typescript
describe('app module', () => {
  it('should quit the application', async () => {
    // test implementation
  });
});
```

### Process-Specific APIs

**Main Process APIs:**
- Location: `lib/browser/api/`
- Examples: `app`, `BrowserWindow`, `Menu`, `dialog`
- Full Node.js and Electron API access

**Renderer Process APIs:**
- Location: `lib/renderer/api/`
- Examples: `ipcRenderer`, `webFrame`, `contextBridge`
- Limited API for security

**Common APIs:**
- Location: `lib/common/api/`
- Examples: `nativeImage`, `shell`
- Available in all processes

### Event Handling Pattern

```typescript
// Emitting events from C++
app.emit('ready');

// Listening in JavaScript
app.on('ready', () => {
  console.log('App is ready');
});
```

### IPC Communication

```typescript
// Main process
ipcMain.handle('my-channel', async (event, arg) => {
  return 'response';
});

// Renderer process
const result = await ipcRenderer.invoke('my-channel', 'arg');
```

---

## Security Considerations

### Multi-Context Architecture

Electron has multiple security layers:

1. **Sandboxed Renderer** (`lib/sandboxed_renderer/`)
   - Limited API surface
   - No Node.js by default
   - Most secure

2. **Isolated Context** (`lib/isolated_renderer/`)
   - Separates preload from page context
   - Use `contextBridge` for safe exposure

3. **Preload Realm** (`lib/preload_realm/`)
   - Separate realm for preload scripts
   - Controlled API exposure

### Security Best Practices

1. **Enable Context Isolation** by default
2. **Use `contextBridge`** to expose APIs to renderer
3. **Validate all IPC input** in main process
4. **Avoid `nodeIntegration: true`** in production
5. **Use `sandbox: true`** when possible
6. **Validate URLs** before loading
7. **Be cautious with `allowRunningInsecureContent`**

### Code Review for Security

When reviewing or writing code:
- ✅ Check for XSS vulnerabilities
- ✅ Validate all external input
- ✅ Use parameterized queries (SQL)
- ✅ Avoid `eval()` and `Function()`
- ✅ Sanitize file paths
- ✅ Check OWASP Top 10 vulnerabilities

---

## Common Pitfalls and Best Practices

### For AI Assistants Working on Electron

#### ✅ DO:

1. **Understand Process Architecture**
   - Know whether you're in main, renderer, or utility process
   - APIs are process-specific
   - Don't use main process APIs in renderer

2. **Follow Two-Layer Architecture**
   - Modify both C++ (shell/) and TypeScript (lib/) for API changes
   - Keep them in sync
   - Update tests and docs together

3. **Use Existing Patterns**
   - Look for similar existing code before creating new patterns
   - Follow file naming conventions
   - Use helper utilities in `lib/common/`

4. **Test Thoroughly**
   - Write tests for all changes
   - Test on multiple platforms when possible
   - Use test helpers from `spec/lib/`

5. **Clean Up Resources**
   - Close windows in tests
   - Clear event listeners
   - Prevent memory leaks

6. **Update Documentation**
   - API docs in `docs/api/`
   - Include code examples
   - Document platform-specific behavior

7. **Check Chromium Patterns**
   - Electron follows Chromium conventions
   - Use Chromium abstractions and types
   - Consult Chromium docs for C++ code

8. **Use Semantic Commits**
   - Follow conventional commits format
   - Sign all commits
   - Write descriptive commit messages

#### ❌ DON'T:

1. **Don't Guess File Locations**
   - Use glob/grep to find files
   - Check existing similar code
   - Ask if uncertain

2. **Don't Mix Process Types**
   - Don't use browser APIs in renderer
   - Respect process boundaries
   - Use IPC for cross-process communication

3. **Don't Skip Tests**
   - Always add tests for new features
   - Update tests for bug fixes
   - Don't assume tests will pass

4. **Don't Ignore Linting**
   - Run `npm run lint` before committing
   - Fix all linting errors
   - Pre-commit hooks will catch issues

5. **Don't Break Platform Compatibility**
   - Test on all platforms if possible
   - Use platform checks for OS-specific code
   - Document platform limitations

6. **Don't Modify Dependencies Directly**
   - Use patches in `patches/` directory
   - Don't alter `package.json` dependencies (maintainers only)
   - Follow dependency upgrade policy

7. **Don't Create New Patterns Without Reason**
   - Follow established patterns
   - Discuss major architectural changes
   - Keep codebase consistent

8. **Don't Forget Documentation**
   - Update API docs with code changes
   - Add examples to documentation
   - Update breaking-changes.md if needed

### Debugging Tips

1. **Use `npm start`** to launch development build
2. **Use `npm run repl`** for interactive testing
3. **Check logs** in CI for test failures
4. **Use `ifit()` / `ifdescribe()`** for platform-specific tests
5. **Read Chromium docs** for understanding C++ code
6. **Check `patches/` directory** for known issues with dependencies

### Performance Considerations

1. **Lazy load modules** (follow module-list pattern)
2. **Avoid synchronous IPC** in renderer
3. **Use `requestIdleCallback`** for non-critical work
4. **Profile before optimizing**
5. **Consider V8 heap limits**

### Working with Large Files

1. **Use streaming** for large file operations
2. **Consider utility process** for heavy processing
3. **Don't block main process** event loop
4. **Use workers** for CPU-intensive tasks

---

## Quick Reference

### Key Files to Know

| File | Purpose |
|------|---------|
| `BUILD.gn` | Main GN build configuration |
| `DEPS` | Dependency versions and patches |
| `package.json` | NPM scripts and dependencies |
| `tsconfig.json` | TypeScript configuration |
| `.eslintrc.json` | JavaScript/TypeScript linting rules |
| `filenames.gni` | Source file organization |
| `docs/development/coding-style.md` | Coding standards |
| `docs/development/pull-requests.md` | PR workflow |

### Common Module Locations

| Module Type | C++ Location | JS Location | Tests |
|-------------|-------------|-------------|-------|
| Main Process API | `shell/browser/api/` | `lib/browser/api/` | `spec/api-*-spec.ts` |
| Renderer API | `shell/renderer/api/` | `lib/renderer/api/` | `spec/api-*-spec.ts` |
| Common API | `shell/common/api/` | `lib/common/api/` | `spec/api-*-spec.ts` |

### Useful Commands Quick Reference

```bash
# Linting
npm run lint              # All
npm run lint:js          # JS/TS only
npm run lint:cpp         # C++ only
npm run lint:docs        # Docs only

# Testing
npm test                 # All tests
npm run test -match=foo  # Specific test

# Development
npm start                # Launch Electron
npm run repl             # REPL mode

# Type Checking
npm run tsc              # TypeScript check
npm run create-typescript-definitions  # Generate .d.ts
```

### Platform Detection

```typescript
// In TypeScript/JavaScript
process.platform === 'darwin'  // macOS
process.platform === 'win32'   // Windows
process.platform === 'linux'   // Linux

// In tests
ifit(process.platform === 'darwin')('macOS test', () => {});
```

```cpp
// In C++
#if BUILDFLAG(IS_MAC)
  // macOS code
#elif BUILDFLAG(IS_WIN)
  // Windows code
#elif BUILDFLAG(IS_LINUX)
  // Linux code
#endif
```

---

## Additional Resources

### Documentation Links

- [Electron Documentation](https://electronjs.org/docs)
- [API Documentation](https://electronjs.org/docs/api)
- [Development Guides](https://electronjs.org/docs/development)
- [Chromium Coding Style](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/styleguide/styleguide.md)
- [Chromium Important Abstractions](https://www.chromium.org/developers/coding-style/important-abstractions-and-data-structures)

### Community

- [GitHub Issues](https://github.com/electron/electron/issues)
- [GitHub Discussions](https://github.com/electron/electron/discussions)
- [Discord](https://discord.gg/electron)

### Code Owners

See `.github/CODEOWNERS` for area-specific maintainers.

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-17 | 1.0.0 | Initial creation - Comprehensive AI assistant guide |

---

## Contributing to This Document

This document should be updated when:
- Major architectural changes occur
- New development patterns are established
- Build system changes significantly
- Directory structure changes
- New conventions are adopted

To update: Submit a PR with changes to `CLAUDE.md` and update the version history.

---

**Remember:** This is a large, mature codebase with well-established patterns. When in doubt, look for existing examples and follow the patterns you find. The Electron team has created consistent conventions throughout the codebase—use them!
