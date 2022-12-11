This software is available in a custom Homebrew tap: https://github.com/z3ntu/homebrew-openrazer

```
brew install z3ntu/openrazer/razer_test
```

You have to make sure the dbus and razer_test services are being started:
```
brew services start dbus
brew services start razer_test
```

You might need to allow razer_test operation in System Preferences -> Security & Privacy -> Privacy -> Input Monitoring -> razer_test

---

**The instructions below are useful when you want to compile it from source for development and testing.**

### Pre-Build
1. Install Homebrew from https://brew.sh  
** After installed, Homebrew checks for updates everytime a user installs a package.

2. Run the following command to install the packages needed for building and compiling:  
`brew install pkg-config python qt meson dbus`

3. Run the following command to start the D-Bus service and set it to run after reboots:  
`brew services start dbus`

4. Run the following to allow Meson to find the qt5 package for compile requirements:  
`export PATH=$PATH:/usr/local/opt/qt/bin`

### Build
Run the following commands to build the project:
```
# The `--wrap-mode forcefallback` option is required!
meson -Dbuild_bringup_util=true -Dbuild_tests=true --wrap-mode forcefallback builddir
ninja -C builddir
```
