### Config quilt
```Bash
cat > ~/.quiltrc <<EOF
QUILT_DIFF_ARGS="--no-timestamps --no-index -p ab --color=auto"
QUILT_REFRESH_ARGS="--no-timestamps --no-index -p ab"
QUILT_SERIES_ARGS="--color=auto"
QUILT_PATCH_OPTS="--unified"
QUILT_DIFF_OPTS="-p"
EDITOR="nano"
EOF
```

### Make an linux kernel patch
```Bash
make target/linux/{clean,prepare} V=s QUILT=1
cd build_dir/target-arm_xscale_musl-1.1.16_eabi/linux-kirkwood/linux-4.4.92/
quilt series
quilt new platform/120-iomega_ix2_200.patch  #ou quilt push platform/120-iomega_ix2_200.patch
quilt edit arch/arm/boot/dts/kirkwood-iomega_ix2_200.dts
quilt diff
quilt refresh
cd ../../../../
make target/linux/update package/index V=s
```
