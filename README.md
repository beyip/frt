# frt

Downloads for the **frt** programming language: the Linux single-file package and
the Windows installer, portable copy and standalone compiler.

The source tree is kept in a private repository; this one only hosts releases.

Website: https://beyip.github.io/frt/ (learning, innovations, downloads)

## Linux (x86_64)

```sh
curl -LO https://github.com/beyip/frt/releases/download/v1.0.0/frt-1.0.0-linux-x86_64.run
chmod +x frt-1.0.0-linux-x86_64.run
./frt-1.0.0-linux-x86_64.run --yes
frt version
```

The package installs into `~/.local`, compiles the runtime for the machine and
adds `~/.local/bin` to the PATH. `sudo` installs for every user. Flags:
`--lang tr`, `--uninstall`, `run some.frt`, `editor .`.

## Windows (x86_64)

| File | Use |
|---|---|
| `frt-1.0.0-windows-x86_64-setup.exe` | installer (silent: `/S`) |
| `frt-1.0.0-windows-x86_64.zip` | portable copy, unzip and run `frt.exe` |
| `frt.exe` | the compiler alone (patch an existing installation) |

## Requirements

| Platform | What is needed |
|---|---|
| Linux | gcc, make; for GUI programs the X11/Xft libraries (every desktop has them); `git` for packages, `curl` or `wget` for updates |
| Windows | nothing extra; the package ships MinGW-w64 `gcc` |

## Packages

Programming languages and libraries live in the catalog
[beyip/frt-packages](https://github.com/beyip/frt-packages):

```sh
frt install tk
frt run
```

## Updates

```sh
frt upgrade --check
frt upgrade --yes
```

Every download is verified against the `.sha256` file published next to it.

## Checksums

`SHA256SUMS.txt` in the release lists all four files.

## License

MIT for the tools and the standard library; packages carry their own license.
