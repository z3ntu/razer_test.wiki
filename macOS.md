Pre-Build
1. Install Homebrew from https://brew.sh
  ** After installed, Homebrew checks for updates everytime a user installs a package.

2. Run the following command to install the packages needed for building and compiling:
`brew install pkg-config python qt meson dbus`

3. Run the following command to start the D-Bus service and set it to run after reboots:
`brew services start dbus`

4. Run the following to allow Meson to find the qt5 package for compile requirements:
`export PATH=$PATH:/usr/local/opt/qt/bin`

Build
1. Run the following command to build the project:
`meson -Dbuild_bringup_util=true -Dbuild_tests=true --wrap-mode forcefallback builddir`
  ** On macOS, the `--wrap-mode forcefallback` option is required

Compile
1. Run the following command to compile the project:
`ninja -C builddir test`
