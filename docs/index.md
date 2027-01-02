---
title: Run - Universal REPL and WASI Runtime
description: Run is a universal REPL for 25+ languages and a WASI 0.2 component runtime. Execute code instantly, ship WebAssembly components, and publish to a registry.
---

# run

<p align="center">
  <strong>Polyglot command runner & smart REPL that lets you script, compile, and iterate in 25+ languages without touching another CLI.</strong>
</p>

<p align="center">
  <a href="https://github.com/esubaalew/run/releases/latest">
    <img src="https://img.shields.io/github/v/release/esubaalew/run?style=flat-square&color=orange&logo=github" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/release-passing-brightgreen?style=flat-square" alt="Release passing" />
  <a href="https://docs.rs/run-kit">
    <img src="https://img.shields.io/badge/docs-passing-brightgreen?style=flat-square&logo=rust" alt="Docs passing" />
  </a>
  <a href="https://crates.io/crates/run-kit">
    <img src="https://img.shields.io/crates/v/run-kit.svg?style=flat-square&logo=rust&color=red" alt="crates.io" />
  </a>
  <a href="https://github.com/esubaalew/run/releases">
    <img src="https://img.shields.io/github/downloads/esubaalew/run/total?style=flat-square&color=blue" alt="Downloads" />
  </a>
  <a href="https://github.com/esubaalew/run/stargazers">
    <img src="https://img.shields.io/github/stars/esubaalew/run?style=flat-square&color=yellow" alt="GitHub stars" />
  </a>
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey?style=flat-square" alt="Platform support" />
  <a href="https://github.com/esubaalew/run/blob/master/LICENSE">
    <img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="License" />
  </a>
</p>

> Built in Rust for developers who live in multiple runtimes. `run` gives you a consistent CLI, persistent REPLs, and batteries-included examples for your favorite languages.

---

!!! success "New in run-kit 0.10"
    Custom language aliases (`run alias add`), full extension detection for `run fmt` and `run share`, Run 2.0 CI coverage, and aligned `wasm32-wasip1` targets.

    ```bash
    run alias add p python
    run p -c "print('via custom alias')"
    run fmt examples/kotlin/hello.kt
    run v2 toolchain sync
    ```

    [Custom aliases guide](advanced/aliases.md){ .md-button }

---

!!! success "New in run-kit 0.9"
    `run` now includes a toolchain-aware build cache, diagnostics, formatter dispatch, local file sharing, file watching, JSON output, and curated snippet templates.
    This release also hardens C++ precompiled-header invalidation after compiler upgrades and makes workflow commands visible in `run --help`.

    ```bash
    run doctor
    run cache --stats
    run snippet python http-server > server.py
    run fmt server.py
    run watch server.py
    run --json --timeout 2 python -c "print('scriptable')"
    ```

---

!!! tip "Run 2.0 - WASI Component Runtime"
    **Run 2.0** adds experimental WASI 0.2 component support for cross-language composition, instant startup, and edge deployment.
    
    ```bash
    # Install with v2 support
    cargo install run-kit --features v2
    
    # Try it out
    run v2 --help
    ```
    
    [Learn more about Run 2.0](v2/index.md){ .md-button }

---

## Overview

run is a universal multi-language runner and smart REPL (Read-Eval-Print Loop) written in Rust. It provides a unified interface for executing code across 25 programming languages without the hassle of managing multiple compilers, interpreters, or build tools.

Whether you're a beginner learning your first programming language or an experienced polyglot developer, run streamlines your workflow by providing consistent commands and behavior across all supported languages.

### Who is this for?

- **Beginners**: Learn programming without worrying about complex setup procedures. Just install run and start coding in any language.
- **Students**: Quickly test code snippets and experiment with different programming paradigms across multiple languages.
- **Developers**: Prototype ideas rapidly, test algorithms, and switch between languages seamlessly without context switching.
- **DevOps Engineers**: Write and test automation scripts in various languages from a single tool.
- **Educators**: Teach programming concepts across multiple languages with a consistent interface.

### Why was run created?

Traditional development workflows require installing and configuring separate tools for each programming language. This creates several problems:

- **Time-consuming setup**: Installing compilers, interpreters, package managers, and configuring environments for each language.
- **Inconsistent interfaces**: Each language has different commands and flags for compilation and execution.
- **Cognitive overhead**: Remembering different commands and workflows for each language.
- **Barrier to entry**: Beginners struggle with setup before writing their first line of code.

run solves these problems by providing a single, unified interface that handles all the complexity behind the scenes. You focus on writing code, and run takes care of the rest.

### Why Rust?

run is built with Rust for several compelling reasons:

- **Performance**: Rust's zero-cost abstractions and efficient memory management ensure run starts instantly and executes with minimal overhead.
- **Reliability**: Rust's strong type system and ownership model prevent common bugs like null pointer dereferences and data races, making run stable and crash-resistant.
- **Cross-platform**: Rust compiles to native code for Windows, macOS, and Linux, providing consistent behavior across all platforms.
- **Memory safety**: No garbage collector means predictable performance without unexpected pauses.
- **Modern tooling**: Cargo (Rust's package manager) makes building and distributing run straightforward.
- **Future-proof**: Rust's growing ecosystem and industry adoption ensure long-term maintainability.

## Quickstart

```bash
run --version

run --lang python --code "print('hello, polyglot world!')"

run examples/go/hello/main.go

run doctor

run snippet go goroutine-pool > pool.go

run --json python -c "print('machine readable')"

run

echo '{"name":"Ada"}' | run js --code "const data = JSON.parse(require('fs').readFileSync(0, 'utf8')); console.log(\`hi \${data.name}\`)"

echo "Hello from stdin" | run python --code "import sys; print(sys.stdin.read().strip().upper())"

echo "world" | run go --code 'package main; import "fmt"; import "bufio"; import "os"; func main() { scanner := bufio.NewScanner(os.Stdin); scanner.Scan(); fmt.Printf("Hello, %s!\n", scanner.Text()) }'
```

## Installation

All release assets are published on the [GitHub Releases](https://github.com/esubaalew/run/releases) page. Choose the method that works best for your system:

### Cargo (Rust)

```bash
cargo install run-kit
```

Installs the `run` binary from crates.io. Updating? Run `cargo install run-kit --force`.

### Homebrew (macOS)

```bash
brew install run-kit
```

Installs the `run` binary from Homebrew Core. (Published as `run-kit` because the name `run` is already used by another formula.)

### Debian / Ubuntu

```bash
# Debian / Ubuntu (amd64), using the latest published release.
release=https://github.com/Esubaalew/run/releases/latest/download

# Run in a clean directory; install only after successful verification.
curl -fLSs "$release/run-deb.sha256" -o run-deb.sha256 &&
package=$(awk 'NF == 2 && $2 ~ /^run-kit_[0-9]+\.[0-9]+\.[0-9]+-[0-9]+_amd64\.deb$/ { print $2 }' run-deb.sha256) &&
test -n "$package" &&
curl -fLSs "$release/$package" -o "$package" &&
sha256sum --check run-deb.sha256 &&
sudo apt install "./$package"
```

### Windows (Scoop)

```powershell
scoop install https://github.com/esubaalew/run/releases/latest/download/run-scoop.json
```

### Install script (macOS / Linux / Ubuntu)

```bash
curl -fsSLO https://raw.githubusercontent.com/esubaalew/run/master/scripts/install.sh
chmod +x install.sh
./install.sh --add-path
```

### Build from source

```bash
git clone https://github.com/esubaalew/run.git
cd run
cargo install --path .
```

### Verify installation

```bash
run --version
```

## How it works

`run` shells out to real toolchains under the hood. Each `LanguageEngine` implements a small trait that knows how to:

1. Detect whether the toolchain is available (e.g. `python3`, `go`, `rustc`).
2. Prepare a temporary workspace (compilation for compiled languages, transient scripts for interpreters).
3. Reuse toolchain-aware cached build artifacts for repeated compiled snippets.
4. Execute snippets, files, or stdin streams and surface stdout/stderr consistently.
5. Manage session state for the interactive REPL (persistent modules, stateful scripts, or regenerated translation units).

This architecture keeps the core lightweight while making it easy to add new runtimes or swap implementations.

### Architecture Flow

```mermaid
graph TD
    A[CLI Input] --> B[Parser]
    B --> C{Language Specified?}
    C -->|Yes| E[Engine Selector]
    C -->|No| D[Language Detector]
    D --> E
    E --> F{Toolchain Available?}
    F -->|Yes| G[Language Engine]
    F -->|No| H[Error: Toolchain Not Found]
    G --> I{Execution Mode}
    I -->|REPL| J[Session Manager]
    I -->|One-shot| K[Execute Code]
    J --> L[Stateful Execution]
    K --> M[Capture Output]
    L --> M
    M --> N[Format & Display]
    N --> O[Return Result]
    
    style A fill:#e1f5ff
    style G fill:#fff4e1
    style N fill:#e7ffe1
    style H fill:#ffe1e1
```

## Supported languages

run supports 25+ languages across multiple categories:

| Category | Languages & aliases |
| --- | --- |
| **Scripting & shells** | Bash (`bash`), Python (`py`, `python`), Ruby (`rb`, `ruby`), PHP (`php`), Perl (`perl`), Groovy (`groovy`, `grv`), Lua (`lua`), R (`r`), Elixir (`ex`, `elixir`) |
| **Web & typed scripting** | JavaScript (`js`, `node`), TypeScript (`ts`, `deno`), Dart (`dart`), Kotlin (`kt`, `kotlin`) |
| **Systems & compiled** | C (`c`), C++ (`cpp`, `cxx`), Rust (`rs`, `rust`), Go (`go`), Swift (`swift`), Zig (`zig`), Nim (`nim`), Haskell (`hs`, `haskell`), Crystal (`cr`, `crystal`), C# (`cs`, `csharp`), Java (`java`), Julia (`jl`, `julia`) |

## Examples

Real programs live under the `examples/` tree. Each language has `hello` and `progress` scenarios:

```bash
run examples/rust/hello.rs
run examples/typescript/progress.ts
run examples/python/counter.py
```

## Workflow Commands

| Command | Purpose |
| --- | --- |
| `run doctor` | Check every supported language toolchain and version. |
| `run cache --stats` | Inspect the persistent build cache. |
| `run cache --clear` | Clear cached build artifacts. |
| `run fmt <file>` | Format a file in place with the standard formatter for its language. |
| `run snippet <lang> <name>` | Print a curated, offline template to stdout. |
| `run watch <file>` | Re-run a file whenever it changes. |
| `run share <file> [--port N]` | Serve a local syntax-highlighted HTML view and latest output. |
| `run alias list` | List built-in and custom language aliases. |
| `run alias add <A> <LANG>` | Add a custom alias (persisted in config). |
| `run alias remove <A>` | Remove a custom alias. |
| `--json` | Wrap one-shot execution in a JSON envelope for scripts and CI. |
| `--timeout <seconds>` | Kill child execution after N seconds; `0` means unlimited. |

## REPL

Inside the REPL, you can use these commands:

| Command | Purpose |
| --- | --- |
| `:help` | List available meta commands |
| `:languages` | Show supported languages |
| `:versions [id]` | Show toolchain versions |
| `:lang <id>` or `:<alias>` | Switch the active language (`:py`, `:go`, …) |
| `:detect on/off` | Control snippet language auto-detection |
| `:load path/to/file` | Execute a file inside the current session |
| `:reset` | Clear the accumulated session state |
| `:exit` / `:quit` | Leave the REPL |

## License

Apache 2.0. See [LICENSE](https://github.com/esubaalew/run/blob/master/LICENSE) for details.
