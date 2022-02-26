## Build

### Requirements for the development environment

- Arch Linux based environment (official Arch Linux, Manjaro, termy...)

### Easy way to get started

```bash
git clone --recursive https://github.com/sakkke/termy.git
cd termy
sudo ./build.sh -D
sudo ./build.sh
```

1. `git` command clones `termy` repository with `recursive` option.
`recursive` option adds submodule cloning.
1. `cd` command changes the current directory to cloned `termy`.
1. `sudo ./build.sh -D`: Setup the development environment
1. `sudo ./build.sh`: Run the build script!

### Custom build

Example:

```bash
sudo ./build.sh \
  -K paru-bin \
  -k broadcom-wl \
  -k linux-firmware-marvell \
  -k tigervnc \
  -p dev \
  -p sysrq \
  -p docker \
  -p vivaldi \
  -p misc \
  -p jp
```

Add optional packages:

```bash
sudo ./build.sh -k linux-firmware-marvell
```

#### Localization

Example:

```bash
sudo ./build.sh -p jp
```

### Clean up the build

```bash
sudo ./build.sh -c
```
