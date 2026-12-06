# Building Roguémon

Roguémon builds like the pokeemerald-expansion it is forked from: set up an ARM toolchain for your system (the sections below and `docs/install/` cover each one), then run `make`.

```console
git clone https://github.com/roguemon-game/roguemon
cd roguemon
make -j8
```

This writes `pokeemerald.gba`, a release build (no debug menus). `make RELEASE=0` builds `pokeemerald-dev.gba` with the expansion's debug menus.

**Matching the release.** The released patches are built with the [Arm GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads) 15.2.rel1 (`arm-none-eabi`). With that toolchain on your `PATH`, building `main` (the v1.2.14-beta source) gives exactly the ROM the v1.2.14-beta patch makes (SHA-1 `cd96225c75b3036bb8d4b7d1ade8a67c5a50ae1b`). Another compiler, such as devkitARM, builds a working ROM with different bytes.

**Paths with spaces.** `make` breaks when the project or the toolchain sits under a path with a space in it. Keep both under paths without spaces.

To change the region generator, see [ARCHITECTURE.md](ARCHITECTURE.md) and the host tools in [tools/roguemon](tools/roguemon/README.md), which build and check regions on your computer in seconds, without the ROM.

The rest of this file is pokeemerald-expansion's own guide to setting up a toolchain on each system. If you run into trouble, ask on the Discord (see [README.md](README.md)).

# Setting up a toolchain

## Windows
**Windows needs one of the systems to build the project**

**A note of caution**: As Windows 7 and Windows 8 are officially unsupported by Microsoft, some maintainers are unwilling to maintain the Windows 7/8 instructions. Thus, these instructions may break in the future with fixes taking longer than fixes to the Windows 10/11 instructions.

On Windows, the project can be built using the following systems:
- WSL2, fastest
- WSL1, 7 times slower than WSL2
- Msys2, 20 times slower than WSL2
- Cygwin, 30 timer slower than WSL2

**NOTE**: Only WSL systems are recommended.

[WSL Install instructions](docs/install/windows/WSL.md)

[Msys2 Install instructions](docs/install/windows/MSYS2.md)

[Cygwin Install instructions](docs/install/windows/CYGWIN.md)

## Linux
The project can be built on any Linux distribution.
Distributions with instructions:
- [Ubuntu](docs/install/linux/UBUNTU.md)
- [Debian](docs/install/linux/DEBIAN.md)
- [Arch Linux](docs/install/linux/ARCH_LINUX.md)
- [NixOS](docs/install/linux/NIXOS.md)
- [Fedora](docs/install/linux/FEDORA.md)

Other distributions have to infer what to do from [general instructions](docs/install/linux/OTHERS.md).

## Mac
Some extra considerations exist to get the testing system working.

[Mac instructions](docs/install/mac/MAC_OS.md)

## ChromeOS
Only tested on x86_64 based systems.

[Chrome OS instructions](docs/install/chromeos/CHROME_OS.md)

# Building step by step
Follow these steps to build Roguémon.
1. Navigate to the directory you want to keep the project in, be aware of any system specific limitations.
2. Download Roguémon with `git`

    ```console
    git clone https://github.com/roguemon-game/roguemon
    ```
3. Navigate to the newly downloaded project.

    ```console
    cd roguemon
    ```
4. Build the project.

    ```console
    make
    ```
5. If everything worked correctly, something very similar to this should be seen.

    ```console
    arm-none-eabi-ld: warning: ../../pokeemerald.elf has a LOAD segment with RWX permissions
    Memory region         Used Size  Region Size  %age Used
               EWRAM:      243354 B       256 KB     92.83%
               IWRAM:       30492 B        32 KB     93.05%
                 ROM:    26072244 B        32 MB     77.70%
    cd build/modern && arm-none-eabi-ld  -T ../../ld_script_modern.ld --print-memory-usage -o ../../pokeemerald.elf <objs> <libs> | cat
    tools/gbafix/gbafix pokeemerald.elf -t"POKEMON EMER" -cBPEE -m01 -r0 --silent
    arm-none-eabi-objcopy -O binary pokeemerald.elf pokeemerald.gba
    tools/gbafix/gbafix pokeemerald.gba -p --silent
    ```
    And the build ROM will be in the directory as `pokeemerald.gba`.

# Building guidance

## Parallel builds

See [the GNU docs](https://www.gnu.org/software/make/manual/html_node/Parallel.html) and [this Stack Exchange thread](https://unix.stackexchange.com/questions/208568) for more information.

To speed up building, first get the value of `nproc` by running the following command:
```console
nproc
```
Builds can then be sped up by running the following command:
```console
make -j<output of nproc>
```
Replace `<output of nproc>` with the number that the `nproc` command returned.

`nproc` is not available on macOS. The alternative is `sysctl -n hw.ncpu` ([relevant Stack Overflow thread](https://stackoverflow.com/questions/1715580)).

### Other toolchains

To build using a toolchain other than devkitARM, override the `TOOLCHAIN` environment variable with the path to your toolchain, which must contain the subdirectory `bin`.
```console
make TOOLCHAIN="/path/to/toolchain/here
```
The following is an example:
```console
make TOOLCHAIN="/usr/local/arm-none-eabi"
```
To compile the `modern` target with this toolchain, the subdirectories `lib`, `include`, and `arm-none-eabi` must also be present.

### Building with debug info

To build **pokeemerald.elf** with debug symbols and debug-compatible optimization under a modern toolchain:
```console
make debug
```

# Useful additional tools

* [porymap](https://github.com/huderlem/porymap) for viewing and editing maps
* [porytiles](https://github.com/grunt-lucas/porytiles) for add new metatiles for maps
* [poryscript](https://github.com/huderlem/poryscript) for scripting ([VS Code extension](https://marketplace.visualstudio.com/items?itemName=karathan.poryscript))
* [Tilemap Studio](https://github.com/Rangi42/tilemap-studio) for viewing and editing tilemaps
