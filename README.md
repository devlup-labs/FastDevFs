# FastDevFS

FastDevFS is an experimental C++17 filesystem built on FUSE3. It includes a
filesystem daemon, a management CLI, SHA-256-based deduplication components,
and persistent filesystem metadata.

## Purpose and status

FastDevFS aims to reduce storage use by identifying duplicate data in a
user-space filesystem and reusing it, rather than storing repeated content.
It also includes library-deduplication features and persistent metadata.
Deduplication is distinct from compression: it avoids repeated copies; it
does not, by itself, make individual files smaller.


## Requirements

- Ubuntu or Debian Linux with FUSE3
- A C++17 compiler, CMake, and pkg-config
- Internet access for the first CMake configure (GoogleTest and CLI11 are
  fetched by CMake)

Install the system dependencies:

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake pkg-config libfuse3-dev fuse3
```

## Build

```bash
git clone https://github.com/devlup-labs/FastDevFs.git
cd FastDevFs
cmake -S . -B build
cmake --build build --parallel
```

This produces `build/fastdevfs` (the FUSE filesystem) and
`build/fastdevfs-cli` (the management CLI).

## Run

Run the daemon from the repository root because its default config, model, and
tracked-library paths are relative to the current directory:

```bash
mkdir -p "$HOME/fastdevfs-mount"
sudo ./build/fastdevfs -f "$HOME/fastdevfs-mount"
```

The mountpoint must exist and should be empty. `-f` runs in the foreground;
press **Ctrl+C** to stop and unmount. If running without `-f`, unmount with:

```bash
sudo fusermount3 -u "$HOME/fastdevfs-mount"
```

The management CLI can start the filesystem and manage configuration and
deduplication-related operations:

```bash
./build/fastdevfs-cli --help
sudo ./build/fastdevfs-cli start --mountpoint "$HOME/fastdevfs-mount"
```

The default settings are in [`config.ini`](config.ini). Runtime persistence
files are configured there and default to paths under `/tmp`.

## Tests

```bash
ctest --test-dir build --output-on-failure
```

## Documentation

- [Build and run guide](How_TO_Run.md)
- [CLI guide](docs/CLI_GUIDE.md)
- [Tests](docs/TESTS.md)
- [Design and concepts](docs/CONCEPTS.md)
- [Algorithms](docs/ALGORITHMS.md)
