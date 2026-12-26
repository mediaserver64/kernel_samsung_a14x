# NERV kernel CI for Galaxy A14 5G

Build scripts and GitHub Actions CI for the Galaxy A14 5G (`a14x`, Exynos 1330 / `s5e8535`) default kernel of (NEO)NERV.

The kernel source lives on the `seventeen` branch of this repository.

## CI

Run the **Build kernel** workflow from the Actions tab:

- `kernel_ref`: kernel branch/tag/commit to build (default: `seventeen`)
- `release`: upload the images to a new GitHub Release
- `changelog`: optional release notes

Release assets, per target:

| File | Content |
| --- | --- |
| `Image-<target>` | Kernel image |
| `dtbo-<target>.img` | DTBO image |
| `dtb-<target>` | SoC base DTB (vendor_boot) |
| `modules-<target>.tar.gz` | Stripped kernel modules |
| `sha256sums-<target>.txt` | Checksums |

## Local build

```sh
git clone -b seventeen https://github.com/mediaserver64/kernel_samsung_a14x kernel
./build.sh a14x
```

Output is placed in `dist/`. `KERNEL_DIR`, `LLVM_DIR`, `OUT_DIR` and `DIST_DIR` can be overridden through the environment.
