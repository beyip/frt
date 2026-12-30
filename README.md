# frt — downloads

Linux and Windows builds of frt, the compiler, the standard library and the
editor. **This repository holds the release and this README; it does not hold the
source.** Everything that is shipped is in the archives on the
[release](https://github.com/beyip/frt/releases/latest), each with a `.sha256`
beside it (made by frt itself, not by coreutils).

## Linux

```sh
curl -LO https://github.com/beyip/frt/releases/download/v1.0.0/frt-1.0.0-linux-x86_64.run
chmod +x frt-1.0.0-linux-x86_64.run
./frt-1.0.0-linux-x86_64.run              # installs into ~/.local (asks first)
sudo ./frt-1.0.0-linux-x86_64.run --yes   # for every user, under /usr/local
export PATH="$HOME/.local/bin:$PATH"
frt version                               # frt 1.0.0
frt-editor .
```

Flags: `--yes`, `--lang tr`, `--prefix DIR`, `--upgrade`, `--uninstall`, `--help`.
Run it as `./frt-1.0.0-linux-x86_64.run`, not `sh frt-1.0.0-linux-x86_64.run`.

The `.run` is one static file: the compiler, the editor, `std/`, `runtime/` and
`lang/` in one executable. `frt run a.frt` and `frt-editor .` work from it before
anything is installed.

## Windows

Unpack `frt-1.0.0-windows-x86_64.zip`; `bin\frt.exe` and `bin\frt-editor.exe` find
`std\`, `runtime\` and `lang\` beside them. `frt.exe` is in the release on its own
too, and it needs nothing beside it: the runtime and the modules travel inside it.

## What is in the release

| file | what it is |
| --- | --- |
| `frt-1.0.0-linux-x86_64.run` | the compiler and the editor, one static file, no libc |
| `frt-1.0.0-windows-x86_64.zip` | the compiler and the editor for Windows x86_64, with `std/`, `runtime/`, `lang/` and the examples beside them |
| `frt.exe` | the Windows compiler alone, and it needs nothing beside it |
| `*.sha256` | one for each of the above |

There is no `frt-editor.exe` asset: the Windows editor is `bin\frt-editor.exe`
inside the zip.

## Upgrading

`frt upgrade` reads the version out of `compiler/version.frt`, so it only offers a
release when the version moves. The 1.0.0 assets were replaced in place on
2026-12-24 and the version number has not changed: install the `.run` again, or
unpack the `.zip` over the old one, to get the current build.

## Packages

Packages for frt are public and separate from this repository:
[`frt-tk`](https://github.com/beyip/frt-tk) (a tkinter-like GUI) and
[`frt-packages`](https://github.com/beyip/frt-packages) (the package catalog).
