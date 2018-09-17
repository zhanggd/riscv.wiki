# When running the build.sh, it happens to report the error like: 

Starting RISC-V Toolchain build process

mkdir: missing operand
Try 'mkdir --help' for more information.

This is caused by the riscv-openocd tool, which accidentally is empty after git submodule command!

Then I clone riscv-openocd, and then, configire it using ./bootstrap, this command will download jimtcl, without which the build command will report errors again.

Problems solved!
