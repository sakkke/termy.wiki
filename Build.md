## Build

```bash
git clone --recursive https://github.com/sakkke/termy.git
cd termy
sudo ./build.sh -D
sudo ./build.sh
```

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
