## Compiling from source

If you want to compile Findomain from the source, make you that you have the [build dependencies](https://github.com/Findomain/Findomain/wiki/Requirements) installed.

* Download the [latest stable release](https://github.com/Findomain/Findomain/releases/latest) or clone the Findomain repo, extract the files if needed and change the directory to the folder where the source code is located. Once that's done, execute in your terminal:

```
$ cargo build --release
$ ./target/release/findomain --help
```
You should see the Findomain help menu.

## Using packages provided by operating systems (recommended)

* ArchLinux and ArchLinux-based

```
# pacman -S findomain
```

* Pentoo

```
# emerge net-analyzer/findomain
```

* Mac OS using [Homebrew](https://brew.sh/)

```
$ brew install findomain
```

* FreeBSD/DragonFly BSD

```
# pkg install findomain
```

* NixOS

```
$ nix-env -i findomain
```

* [Termux](https://termux.com/) for Android

```
$ pkg install findomain
```

## Using upstream precompiled binaries

We make available precompiled binaries for different platforms which you just have to download and use.

* [Linux x86_64](https://github.com/Edu4rdSHL/findomain/releases/latest/download/findomain-linux).
* [Linux i386 (32 bits)](https://github.com/Edu4rdSHL/findomain/releases/latest/download/findomain-linux-i386).
* [Windows x86_64](https://github.com/Edu4rdSHL/findomain/releases/latest/download/findomain-windows.exe).
* [Aarch64](https://github.com/Edu4rdSHL/findomain/releases/latest/download/findomain-aarch64).
* [ARMv7](https://github.com/Edu4rdSHL/findomain/releases/latest/download/findomain-rpi).

For convenience, it is recommended that you put the binary in the [PATH](https://en.wikipedia.org/wiki/PATH_(variable)) of your operating system with the file name `findomain`, that way you can just run `findomain` from anywhere.