## Build

### Requirements for the development environment

- Arch Linux based environment (official Arch Linux, Manjaro, termy)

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

`build.sh` is the wrapper script for `makearchiso`.
So `build.sh` receives options exactly the same `makearchiso`.

#### Some typical options of `build.sh`

Option | description
--- | ---
`-D` | Setup development environment
`-c` | Clean up files
`-h` | Show help
`-k <package_name>` | Add any package to install to the live image
`-r` | Run the live image

See descriptions of all options: `./build.sh -h`

#### Examples of custom build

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

```bash
sudo ./build.sh -k linux-firmware-marvell
```

#### Localization

`termy` can be localized using a profile.
The profile name for localization uses the rule of [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).
For Example, ISO 3166-1 alpha-2 code for Japan is `jp`.

Localize with `jp`:

```bash
sudo ./build.sh -p jp
```

## Run the built image

```
./build.sh -r
```

`./build.sh -r` runs the built image using `run_archiso` command.

## Clean up the build

```bash
sudo ./build.sh -c
```
