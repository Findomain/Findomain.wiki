The next dependencies are required to build Findomain:

- [Rust](https://rust-lang.org/): to compile the source code because the tool was programmed in Rust.
- [Perl](https://www.perl.org/): to build [openssl-sys](https://crates.io/crates/openssl-sys).
- [Make](https://www.gnu.org/software/make): to build [openssl-sys](https://crates.io/crates/openssl-sys).

The packages mentioned above are available on most linux distributions, use `$ your_package_manager install rust perl make`.

For ArchLinux and ArchLinux-based distros:

```
# pacman -S --needed cargo make perl
```

For Debian and Debian-based distros:

```
# apt install cargo make perl
```

For Windows [TODO]

