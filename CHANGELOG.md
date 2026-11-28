# run-that-app changelog

# 0.43.4

- API: exports the config filename

# 0.43.3

- new app: alphasort

# 0.43.2

- more precise exported type signatures

# 0.43.1

- export the platform API

# 0.43.0

- support for Python applications
- app: pyright, sqlfmt

# 0.42.6

- make ruff run on Windows

# 0.42.5

- make uv run correctly on Windows

# 0.42.4

- handles carrier applications properly
- improved Windows compatibility

## 0.42.3

- app: hadolint

## 0.42.2

- check for existing installation after waiting for lock

## 0.42.1

- improved error messages

## 0.42.0

- runs npm packages by calling their shell script
- verifies the version of globally loaded npm packages
- displays the version of other apps scripts loaded from the global path in verbose mode

## 0.41.0

- executes npm by calling it's official shell script via the OS shell rather than guessing the JS file
- downloads binaries for keep-sorted

## 0.40.0

- bundled apps no longer need separate entries in the run-that-app file,
  just list their carrier app
- uses correct carrier executable names on Windows

## 0.39.2

- Rust API debuggability improvements

## 0.39.1

- Rust API debuggability improvements

## 0.39.0

- Added support for applications distributed as a Node.JS packages.
- RTA now handles concurrent installation of the same application correctly:
  - the first process performs the installation
  - later processes wait for the first process to finish
  - waiting processes reuse the completed installation or retry if it failed
- RTA now detects incomplete previous installations, discards them, and retries automatically.
- Optimized the Yard folder structure:
  - added top-level `locks` and `staging` folders for lockfiles and installation work
  - flattened the `apps` folder hierarchy to use the `app@version` format
- apps: deno, gherkin-lint, Markdown-Lint, Prettier, Text-Runner

## 0.38.0

- the API now exports a `Command` placeholder that allows inspection

## 0.37.3

- all internal non-error messages to go STDERR

## 0.37.2

Update for release as a Rust crate.

## 0.37.1

Update for release as a Rust crate.

## 0.37.0

- app: prettier-standalone

## 0.36.0

- app: lefthook
- now extracts the correct filename out of .gz archives on Windows

## 0.35.0

- RTA can now compile Rust apps from remote repos like GitHub
  in addition to the existing ability to compile from crates.io
- app: delete-empty-folders, yamlfmt

## 0.34.0

- app: snyk

### 0.33.0

BREAKING CHANGE: the downloader now requires to provide the version to install via the named `--version` parameter

- the downloader now supports the `--name` argument to save the binary under a specific name
- apps: pyrefly

### 0.32.0

- apps: rumdl

### 0.31.0

- apps: biome, gum, ty

### 0.30.0

- fix mdbook artifact URLs
- `--install-all` command
- the config file now contains a comment linking to documentation
- apps: bun, ruff

### 0.29.0

- apps: fd

### 0.28.0

- `--reinstall` command

### 0.27.0

- app: conc

### 0.26.1

- prints the version of the app when downloading
- prepends instead of appends the path to bundled executables to the existing system PATH
- uses platform-specific path separators

### 0.26.0

- apps: taplo
- does now print correct versions for deadcode

### 0.25.0

- apps: uv, rclone

### 0.24.2 (2025-11-5)

- support for exhaustruct v4 and higher

### 0.24.1 (2025-11-1)

- support exhaustruct versions other than 3

### 0.24.0 (2025-10-21)

- `--install` command

### 0.23.0 (2025-10-14)

- app: cucumber-sort

### 0.22.0 (2025-10-08)

- config file now has name `run-that-app` (no longer hidden)

### 0.21.0 (2025-10-07)

- app: contest

### 0.20.0 (2025-10-07)

- sorts the config file when adding new apps
- says for which app the version is missing

### 0.19.1 (2025-10-03)

- fix wrong message when config file not found

### 0.19.0 (2025-09-22)

- app: keep-sorted

### 0.18.0 (2025-06-16)

- app: funcorder

### 0.17.0 (2025-06-05)

- renamed config file from .app-versions to .run-that-app

### 0.16.0 (2025-06-04)

- renamed config file from .tools-versions to .app-versions

### 0.15.1 (2025-05-22)

- reduced binary size

### 0.15.0 (2025-04-19)

- adds `--from-source` flag to always install an app from source

### 0.14.2 (2025-04-13)

- no longer break config file format while updating versions

### 0.14.1 (2025-03-28)

- improves compatibility with older libc versions

### 0.14.0 (2025-02-28)

- "add" command

### 0.13.0 (2025-02-17)

- can now call applications by application name: `rg@14.1.1` instead of `ripgrep@14.1.1`

### 0.12.0 (2025-02-15)

- added ripgrep

### 0.11.0 (2025-02-03)

- `--include` option to include other files into the PATH

### 0.10.6 (2025-01-27)

- extracting archives makes executables properly executable

### 0.10.5 (2025-01-27)

- npm and npm: run correctly on first run

### 0.10.4 (2025-01-24)

- npm and npx: run correctly on Windows
- depth: fix Windows download
- go: fix tags
- staticcheck: fix installation from source
- node-prune: fix installation from source
- ireturn: fix installation from source
- govulncheck: fix identification
- goreleaser: fix identification, no longer installs from source
- ghokin: fix archive download
- gh: fix executable path on Windows
- node: fix executable path on Windown
- prints "not found" messages in yellow instead of red now because they are not necessarily error conditions

### 0.10.3 (2025-01-13)

- fix the filepath of the Windows archive for mdbook

### 0.10.2 (2025-01-13)

- makes the executable file of an application executable if needed after extracting from archive

### 0.10.1 (2025-01-13)

- fixes the path to the mdbook-linkcheck executable when installing from source

### 0.10.0 (2025-01-13

- apps: mdbook-linkcheck

### 0.9.0 (2024-12-28)

- Can now compile Go-based tools using an RTA-installed Go toolchain ([#237](https://github.com/kevgo/run-that-app/issues/237)).
- Adds executables of the application to run to the PATH of the subshell ([#298](https://github.com/kevgo/run-that-app/issues/298)).

### 0.8.1 (2024-10-19)

- apps: node-prune

### 0.8.0 (2024-10-19)

- list of apps is now displayed via the `--apps` (for a complete list) or `-a` (for the app names only) switch
- apps: tikibase

### 0.7.1 (2024-09-15)

- finds the mdbook executable in a subfolder after installation from source

### 0.7.0 (2024-09-15)

- apps: govulncheck, staticcheck

### 0.6.1 (2024-05-31)

- fix bug when compiling ghokin from source
- improve CLI output format
- massively more robust code without possibilities for crashes and panics

### 0.6.0 (2024-05-05)

- apps: exhaustruct, ireturn

### 0.5.0 (2024-03-14)

The `.tool-versions` file can now define multiple versions. RTA tries versions from left to right until it finds one that it can run on your hardware.

The `--which` command now returns a non-zero exit code if the given app isn't available on your machine.

All apps now have all-lowercase names. The `mdBook` app is now `mdbook`.

When running externally installed apps, _run-that-app_ now verifies that the executable it found is actually is the app. It also
determines whether the version of the globally installed application matches version restrictions declared by your code base.

End-to-end tests: run `cargo run -- --test` to verify that all installation methods of all apps work for the latest app version. See `DEVELOPMENT.md` for details.

### 0.4.1 (2024-02-29)

- fixed installation of `scc` from source

### 0.4.0 (2024-02-11)

- can now execute in subfolders of the folder that contains the `.tools-versions` file
- `--error-on-output` option
- print available versions using `--versions` and `--versions=<amount>`
- apps: go, goda, gofmt, npx, mdBook

### 0.3.0 (2023-12-18)

- renames the executable from `run-that-app` to `rta`
- renames `--show-path` to `--which`
- prints the name of the app being installed
- apps: Node.js, npm, deadcode

### 0.2.1 (2023-12-05)

- updates to the release marked as latest on GitHub

### 0.2.0 (2023-12-05)

- `run-that-app --update` updates the versions in `.tool-versions`

### 0.1.1 (2023-12-02)

- apps: ghokin

### 0.1.0 (2023-11-30)

- `--available` command indicates via the exit code whether an application is available
- `--show-path` command displays the path of the executable instead of running it
- `--optional` parameter makes the app do nothing if the app isn't available
- `--include-global` parameter runs a globally installed app if the app cannot be installed
- config file (.tool-versions) for defining the versions of tools to run
- bugfix: install from Go source
- bugfix: install alphavet from source

### 0.0.5 (2023-11-28)

- apps: actionlint

### 0.0.4 (2023-11-23)

- installation of run-that-app on PowerShell
- bugfix: gh on Windows

### 0.0.3 (2023-11-20)

- apps: add goreleaser

### 0.0.2 (2023-11-17)

- compression: add `.tar.xz` support
- apps: fixes for golangci-lint and shellcheck

### 0.0.1 (2023-11-14)

- installation methods: downloading binaries, compile from source
- apps: alphavet, depth, dprint, gh, gofumpt, golangci-lint, scc, shellcheck, shfmt
- logging with namespaces for downloading and extracting
- shell output
