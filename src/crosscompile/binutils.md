# Binutils

[Binutils Home Page](https://www.gnu.org/software/binutils/)

### Description

> The GNU Binutils are a collection of binary tools. The main ones are:
> - ld - the GNU linker.
> - as - the GNU assembler.
>
> But they also include:
> - addr2line - Converts addresses into filenames and line numbers.
> - ar - A utility for creating, modifying and extracting from archives.
> - c++filt - Filter to demangle encoded C++ symbols.
> - dlltool - Creates files for building and using DLLs.
> - gold - A new, faster, ELF only linker, still in beta test.
> - gprof - Displays profiling information.
> - nlmconv - Converts object code into an NLM.
> - nm - Lists symbols from object files.
> - objcopy - Copies and translates object files.
> - objdump - Displays information from object files.
> - ranlib - Generates an index to the contents of an archive.
> - readelf - Displays information from any ELF format object file.
> - size - Lists the section sizes of an object or archive file.
> - strings - Lists printable strings from files.
> - strip - Discards symbols.
> - windmc - A Windows compatible message compiler.
> - windres - A compiler for Windows resource files.
>
> Most of these programs use BFD, the Binary File Descriptor library, to do low-level manipulation. Many of them also use the opcodes library to assemble and disassemble machine instructions.

### Build commands

`Binutils` documentation recommends an out-of-tree build, so we create a dedicated build directory inside of the extracted source tree. This will later be standard on many of the builds that utilize `meson` and `ninja` and the builds that use `CMake`.

```sh
tar xf $BUILDROOT/src/binutils-{{ versions.binutils }}.tar.xz &&
cd      binutils-{{ versions.binutils }}                      &&

mkdir build &&
cd    build &&

../configure --prefix=$SAROOTFS/tools \
             --with-sysroot=$SAROOTFS \
             --target=$TGT            \
             --disable-nls            \
             --enable-gprofng=no      \
             --disable-werror &&

make 
make install &&

cd ../.. &&
rm -rf binutils-{{ versions.binutils }}
```

### Verify

For sanity checking, check that this installed what we expected:

```sh
tree $SAROOTFS/tools
```

This should print something like (output truncated):

```
/home/adam/buildroot/tools
├── bin
│             ├── x86_64-samadam-linux-gnu-addr2line
│             ├── x86_64-samadam-linux-gnu-ar
│             ├── x86_64-samadam-linux-gnu-as
│             ...
│             └── x86_64-samadam-linux-gnu-strip
├── lib
│             └── bfd-plugins
│                 └── libdep.so
├── share
│             ├── info
│             │...
│             └── man
│                 └── man1
│                     ├── ...
└── x86_64-samadam-linux-gnu
    ├── bin
    │             ├── ar
    │             ...
    │             └── strip
    └── lib
        └── ldscripts
```

### Notes

The meaning of the configure options retained from Linux From Scratch:

`--prefix=$SAROOTFS/tools`

This tells the configure script to prepare to install the binutils programs in the `$SAROOTFS/tools` directory.

`--with-sysroot=$SAROOTFS`

For cross compilation, this tells the build system to look in `$SAROOTFS` for the target system libraries as needed.

`--target=$TGT`

Because the machine description in the `TGT` variable is slightly different than the value returned by the config.guess script, this switch will tell the configure script to adjust binutil's build system for building a cross linker.

`--disable-nls`

This disables internationalization as i18n is not needed for the temporary tools.

`--disable-werror`

This prevents the build from stopping in the event that there are warnings from the host's compiler.
