(build-axon-mini-linux-kernel)=

# Build Vicharak Kernel from source

This guide builds and installs the Axon Mini (QCS6490) Linux kernel as Debian
packages for the Vicharak Debian 13 image.

The build produces:

- `linux-image-<release>`: the kernel, modules, board DTB and overlays (as
  `*.dtbo.disabled`), plus a hook that creates the systemd-boot entry on
  install.
- `linux-headers-<release>`: headers for building modules on the board.

```{list-table}
:header-rows: 1
:class: feature-table

* - Kernel version
  - Status
  - Git Link

* - Kernel 7.1
  - Stable (Recommended)
  - https://github.com/vicharak-in/vicharak-qualcomm-kernel/tree/vicharak-linux-7.1.y
```

## 1. Install the build tools (once)

:::{warning}
It is recommended to use **Ubuntu 20.04** and Higher or **Debian 11**
and Higher environment for building.

You can build on the Axon Mini device itself, so there is no need to transfer
files from your system to Axon Mini via scp.
:::

```bash
sudo apt update
sudo apt install -y build-essential bc bison flex libssl-dev libelf-dev dwarves \
    cpio kmod rsync xz-utils python3 dpkg-dev debhelper fakeroot file git \
    gcc-aarch64-linux-gnu libncurses-dev
```

`gcc-aarch64-linux-gnu` is the cross compiler. The Axon Mini board config picks
it automatically, so nothing needs exporting.

`libncurses-dev` is required for `menuconfig`.

## 2. Get the kernel source

Download the kernel source from
[Vicharak's GitHub](https://github.com/vicharak-in/vicharak-qualcomm-kernel).

```bash
git clone --recurse-submodules -b vicharak-linux-7.1.y \
    https://github.com/vicharak-in/vicharak-qualcomm-kernel.git axon-mini-kernel
cd axon-mini-kernel
```

If you cloned without `--recurse-submodules` and `vicharak/` is empty, run
`git submodule update --init`.

If the checkout has no `vicharak/` directory, add the build scripts:

```bash
git clone https://github.com/vicharak-in/kernel_build_scripts.git vicharak
```

Run every command below from the kernel directory. Never run `make` without
`O=out`: all builds go into `out/`.

## 3. Select the board (once per checkout)

```bash
./vicharak/build.sh vicharak/qcs6490_axon_mini.mk
```

## 4. Build

```bash
DPKG_FLAGS=-d ./vicharak/build.sh -k 2>&1 | tee ../build-axon-mini.log
```

`DPKG_FLAGS=-d` skips a check for arm64 development libraries that an x86
machine does not have. It is required on x86 hosts.

A successful build ends with:

```text
    Running qcs6490_axon_mini/post_kerneldeb
    Axon Mini deb: linux-image-<release>_<date>-axon-mini_arm64.deb
    DTB: qcom/qcs6490-vicharak-axon-mini.dtb
    Overlays (.dtbo.disabled): <N>
    Hook: /etc/kernel/postinst.d/zzz-axon-overlays-<release>
```

The packages are in `out/`. Install only these two on the board:

- `linux-image-<release>_<date>-axon-mini_arm64.deb`
- `linux-headers-<release>_<date>-axon-mini_arm64.deb`

The `-dbg` and `linux-libc-dev` packages are not needed.

## 5. Install on the board

```bash
scp out/linux-image-*_$(date +%Y%m%d)-axon-mini_arm64.deb \
    out/linux-headers-*_$(date +%Y%m%d)-axon-mini_arm64.deb <user>@<board-ip>:~/
```

```{tip}
Replace `<user>` with the board username and `<board-ip>` with the board IP
address. The default Debian account is `vicharak`.
```

On the board, from the directory that contains the `.deb` files:

```bash
sudo dpkg -i linux-image-*-axon-mini_arm64.deb linux-headers-*-axon-mini_arm64.deb
```

Check the boot entry before rebooting. Replace `<release>` with the version,
for example `7.1.0-rc4-axon-mini`:

```bash
cat /boot/efi/loader/loader.conf
cat /boot/efi/loader/entries/<release>.conf
ls /boot/efi/debian/<release>/
```

What to look for:

- `loader.conf` has `default <release>.conf`.
- The entry has a `devicetree` line pointing at `qcs6490-vicharak-axon-mini.dtb`.
- The entry has no `devicetree-overlay` line.
- The directory contains `vmlinuz`, `initrd` and the DTB.

If all three are right:

```bash
sudo reboot
# after boot
uname -r
```

## 6. Changing kernel config options

The board config is `arch/arm64/configs/qcs6490_axon_mini_defconfig`. Every
`-k` build regenerates `out/.config` from it, so a change is only kept if you
save it into that file (step 4 below).

Install the menu library once:

```bash
sudo apt install -y libncurses-dev
```

### Step 1: load the board config

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out qcs6490_axon_mini_defconfig
```

### Step 2: change options

**Option A: `menuconfig` (interactive)**

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out menuconfig
```

| Key | Action |
|---|---|
| `↑` `↓` | Move |
| `Enter` | Open a submenu, or edit a value |
| `Y` | Built in (`[*]` or `<*>`) |
| `M` | Build as a module (`<M>`) |
| `N` | Disable (`[ ]` or `< >`) |
| `Space` | Cycle through the choices |
| `/` | Search for an option by name, for example `/GENI_UART_PORTS` |
| `1`, `2`, … | In search results, jump straight to that option |
| `?` | Help for the option: its dependencies and what it does |
| `Esc Esc` | Go back one level |

To find and change an option:

1. Press `/`, type the name without `CONFIG_` (for example `IMX415`), and press `Enter`.
2. The results show the option's location (for example `Device Drivers → Multimedia support → …`), its current value, and its `Depends on:` line.
3. Press the number next to the result to jump to it.
4. Press `Y`, `M` or `N`. For a number or text value, press `Enter` and type the value.
5. If the option is not visible or cannot be changed, check its `Depends on:` line in the search result or with `?`, and enable those options first.
6. Press `Esc Esc` until you are asked *"Do you wish to save your new configuration?"*, and choose **Yes**. This writes `out/.config`.

**Option B: command line (scriptable)**

```bash
./scripts/config --file out/.config --enable  CONFIG_FOO        # =y
./scripts/config --file out/.config --module  CONFIG_BAR        # =m
./scripts/config --file out/.config --disable CONFIG_BAZ        # off
./scripts/config --file out/.config --set-val CONFIG_QUX 16     # value
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out olddefconfig
```

`olddefconfig` resolves dependencies. Without it, options whose dependencies
are not enabled are silently dropped.

### Step 3: check the result

```bash
grep -E 'CONFIG_FOO|CONFIG_BAR|CONFIG_BAZ|CONFIG_QUX' out/.config
```

Use the option names you changed. If one is not set as expected, a dependency
is missing. Check its `Depends on:` line in `menuconfig` with `/` or `?`.

### Step 4: save to the board defconfig

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out savedefconfig
cp out/defconfig arch/arm64/configs/qcs6490_axon_mini_defconfig
git diff arch/arm64/configs/qcs6490_axon_mini_defconfig
```

`git diff` should show only the options you meant to change. `savedefconfig`
writes a minimal file, so options that are at their default value do not
appear in the file.

### Step 5: build

```bash
DPKG_FLAGS=-d ./vicharak/build.sh -k 2>&1 | tee ../build-axon-mini.log
```

### Quick test without saving

Do steps 1 to 3, then build from the current `out/.config` without
regenerating it:

```bash
DPKG_FLAGS=-d ./vicharak/build.sh -K
```

The next `-k` resets the config to the defconfig. If the change works, do
step 4 to keep it.

### Notes

- Do not use `./vicharak/build.sh -u` to save changes. It reloads the
  defconfig first, which throws away your `menuconfig` or `scripts/config`
  changes.
- After building, you can check an option inside the deb:

```bash
dpkg-deb --fsys-tarfile out/linux-image-*_$(date +%Y%m%d)-axon-mini_arm64.deb \
    | tar -xO --wildcards './boot/config-*' | grep CONFIG_FOO
```

```{warning}
Do not change these. The board image depends on them:

- `CONFIG_EFI_ZBOOT=y`: the boot loader needs the EFI `vmlinuz`.
- `CONFIG_LOCALVERSION="-axon-mini"`: sets the release and package name.
- `CONFIG_ARCH_QCOM`, `CONFIG_SERIAL_MSM_CONSOLE`, and the UFS and QMP PHY
  drivers: needed to boot.
```

## 7. Other commands

| Command | Purpose |
|---|---|
| `./vicharak/build.sh -d` | Build only the DTBs and overlays |
| `DPKG_FLAGS=-d ./vicharak/build.sh -K` | Build the deb from the existing `out/.config` |
| `./vicharak/build.sh -i` | Show the selected board |
| `./vicharak/build.sh -c` | Clean `out/` |
| `./vicharak/build.sh -h` | Help |

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `aarch64-linux-gnu-gcc not found, install the cross compiler!` | `sudo apt install gcc-aarch64-linux-gnu` |
| `Unmet build dependencies: libssl-dev` | Add `DPKG_FLAGS=-d` in front of the build command |
| `The source tree is not clean, please run 'make mrproper'` | `make ARCH=arm64 mrproper`, then build again |
| A board-selection menu appears, or the board seems wrong | `rm -f vicharak/.device.mk`, then repeat step 3 |
| `File not found!` during the config step | Harmless. Axon Mini has no config fragment |
| `Overlays (.dtbo.disabled): 0` | Check `./vicharak/build.sh -d` and `ls out/arch/arm64/boot/dts/qcom/overlays/` |
| `vmlinuz-... is not PE32+` | Re-enable `CONFIG_EFI_ZBOOT=y` (section 6) |

```{seealso}
To flash a full OS image instead of a kernel package, see the
[QDL Flash Tool Guide](../linux-usage-guide/qdl-tool-guide.rst).
```
