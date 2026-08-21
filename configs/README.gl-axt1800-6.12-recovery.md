# GL-AXT1800 Linux 6.12 recovery build

This branch records a reproducible recovery-image build for the GL.iNet
GL-AXT1800 (`glinet,gl-axt1800`). It is based on OpenWrt commit
`d0110a25edf1854813fcb8f03f38d65679bd6378` and builds Linux `6.12.98`.

## Status

- A clean `make -j8 V=s` build completed successfully.
- Factory UBI, factory BIN, sysupgrade BIN, and initramfs FIT images were
  generated.
- The generated FIT identifies Linux `6.12.98` and the
  `glinet_gl-axt1800` device tree.
- The generated manifest contains the expected MMC/SD, ext4, PWM-fan,
  Wi-Fi, LuCI, Samba, Lighttpd WebDAV, Dropbear, and OpenSSH SFTP support.
- All files listed in the generated `sha256sums` passed verification.
- On 2026-08-21, the sysupgrade image's SHA-256 was verified on the production
  GL-AXT1800 and `sysupgrade -T` accepted it with status 0. The image was
  removed from the router's temporary RAM filesystem after the test.

The new images have not been booted on physical hardware. In particular, the
critical acceptance test is mounting and using the existing SD card after cold
boots under the new kernel. A successful build and `sysupgrade -T` do not prove
that test. Do not install the sysupgrade image on a production router until
recovery access and rollback are available and the storage tests have passed.

## Source locks

The source commit is fixed above. `feeds.conf.default` pins each feed to the
commit used by the successful build. The kernel tarball used by the build was:

```text
linux-6.12.98.tar.xz
sha256 a62b6a2d207ff72510e5f47156b7078e1e71797357412411b8e4fff97fc8f4c7
```

`0103-pwm-ipq-fix-period-calculation.patch` backports the PWM period fix from
OpenWrt PR #24479 / commit `8db23dc91a015bf843f1e3fbd0891574594e86f9`.
Its SHA-256 is:

```text
d1be79bfecf1eeec9a810dc4831ddf3085455d0f4fc3edfd1f18e97053465de8
```

## Reproduce

Start from this branch in a clean Linux build environment with the standard
OpenWrt build prerequisites installed.

```sh
./scripts/feeds update -a
while IFS=/ read -r feed package; do
    ./scripts/feeds install -p "$feed" "$package"
done < configs/gl-axt1800-6.12-feed-packages.txt

cp configs/gl-axt1800-6.12-recovery.config .config
make defconfig
make download
make -j"$(nproc)" V=s
```

Installing every package from every feed is intentionally avoided: with these
feed revisions it introduces unrelated recursive Kconfig dependencies. The
feed-package list records only the links used by the successful build.

Expected target output directory:

```text
bin/targets/qualcommax/ipq60xx/
```

Verify the generated checksums from inside that directory:

```sh
sha256sum -c sha256sums
```

The source tree intentionally does not contain generated firmware binaries.

## Reconstruction boundary

The saved router evidence did not contain `/etc/apk/world`. The configuration
therefore reproduces verified installed capabilities using the complete saved
installed-package database; it is not claimed to be a byte-identical
reconstruction of the router's package installation history.
