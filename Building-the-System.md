Building the image from pre-built packages can be done on any system by using the Docker image. Building packages from source is only officially supported on Ubuntu 22.04, just like the duo-buildroot-sdk.

__These instructions are incomplete and out of date! Goodspeed you, brave comrade!__

# Setup

If you plan on only basic customizations (hostname, password, extra APT packages, etc) then only a shallow clone is necessary:

```sh
git clone https://github.com/queenkjuul/milkv-duo-ubuntu
```

If you plan on modifying the source packages (building your own kernel/modules, patching the provided userspace scripts, etc) then you should probably do a full recursive clone:

```sh
git clone --recursive https://github.com/queenkjuul/milkv-duo-ubuntu
```

Note, though, that a full recursive clone will be many gigabytes, and a shallow clone may only be several gigabytes.

You can alternatively grab only the submodules you need after a shallow clone with:

    git submodule update --init <path/to/module>

## Docker

Once the repo is cloned, you can create the Docker image:

```sh
cd scripts
docker build -t milkv-duo-ubuntu .
cd .. # all other commands expect to be run from the project root
```

Commands are then run from the project root directory like this:

`docker run -v $PWD:/project -it milkv-duo-ubuntu ./<COMMAND>`

So in the below examples, to run `build.sh -c`, you would actually run:

`docker run -v $PWD:/project -it milkv-duo-ubuntu ./build.sh -c`

or for `scripts/compile.sh`:

`docker run -v $PWD:/root -it milkv-duo-ubuntu ./scripts/compile.sh`

## Basic Customization

You can run `build.sh -c` to set the system hostname, root password, and CPU frequency mode. You can modify `scripts/second-stage.sh` before running `build.sh` to customize more advanced settings, like DNS servers, ZRAM, `fstab`, and more. Lastly, you can modify `scripts/first-boot.sh` to modify the first-boot behavior, but this isn't recommended.

### Package Customization

To simply add Ubuntu packages, modify `second-stage.sh` before building the image. To install custom packages, or modified versions of system packages, simply but the `.deb` files in the root of the repo (alongside `build.sh`). Any `.deb` file in the repo root will be installed, even if a newer version is available online. This guarantees that if you modify a package in this repo and build it, your version will be built into the image, not my version.

## Advanced - Building Yourself

After making changes to the source packages in this repo, you can use `scripts/compile.sh` to rebuild all of the source and binary packages [NOT TESTED RECENTLY], including the kernel, excluding `extras/`. It calls `debuild` twice per package - once to generate a source package, and again to generate a binary `.deb`. None of these packages are signed by default.

When the build script is run, any and all `.deb` files in the project root will be installed in the target system.

Note that because the `extras/` source packages are a directory down from the root, they are not built by `compile.sh` nor installed automatically after their `.deb` packages are generated. These are third-party projects that I include here unmodified solely to simplify distribution of their cross-compiled binary packages. Build instructions for them are not provided.

### Manual Build Sequence

The two general build commands for each package are:

1. `debuild -S -sa -us -uc` - builds the source package
2. `debuild -ariscv64 -b -us -uc` - builds the binary package

Following the general order of `kernel -> install generated headers package -> build modules -> build everything else` should get you up and running.

When you run `debuild` within one of the modules, the output will be placed in the repo root directory. When you run `./build.sh`, all `*.deb` files in the root directory will be installed automatically - just make sure all the ones you want are built ahead of time.

#### Building Wireless Drivers for a new Kernel

If you are not using the `compile.sh` script, but you are making modifications to the kernel and/or drivers, it is important to note the proper sequence for building them:

1. build the kernel packages
2. install the resulting `linux-headers-milkv-duos_*.deb` package *on the host system*
3. build the wireless modules in `aic8800-milkv-modules-duos`

Note that when using docker, all 3 steps must be run in the same container in order to work. That is, you must install the generated header package *inside the docker container that builds the drivers* if you want the built drivers to work on the target system.
