
Installation is as simple as installing the above, downloading and extracting the zip archive, changing to the new repo's directory,
and run the following command:

### On elementary OS, or with its appcenter remote installed

```bash
flatpak-builder --force-clean --user --install-deps-from=appcenter --install builddir ./io.github.elly_code.jorts.yml
```


### On other systems:

```bash
flatpak run org.flatpak.Builder --force-clean --sandbox --user --install --install-deps-from=flathub --ccache --mirror-screenshots-url=https://dl.flathub.org/media/ --repo=repo builddir io.github.ellie_commons.jorts.yml
```


### The Devel version

```bash
flatpak run org.flatpak.Builder --force-clean --sandbox --user --install --install-deps-from=flathub --ccache --mirror-screenshots-url=https://dl.flathub.org/media/ --repo=repo builddir io.github.elly_code.jorts.devel.yml
```



### On Windows

First go on a Windows box, and install MSYS2
Then run the "./windows/prep.sh" script. It will install all needed dependencies
Then run "./windows/deploy.sh". It will:
* build the app. Meson includes the extra cruft for windows stuff
* then compile it like grandma does when she cooks
* then move it along with needed dependencies in the deploy
* then create an NSIS script for an installer with everything
* then create the installer

The resulting Exe has everything bundled up in it, including uninstaller.
It is built so as to not need admin rights. You can distribute as is.

### Without packaging

Please make sure you have these dependencies first before building Jorts.

`libgranite-7-dev`
`gtk+-4.0`
`libjson-glib-dev`
`libgee-0.8-dev`
`libjson-glib`
`meson`
`libvala`

As of the current date (18Feb2025), here are the package names to install:

```bash
sudo apt install libgranite-7-common libjson-glib-1.0-0 libgee-0.8-2 meson libvala-0.56-0
```

It's recommended to create a clean build environment. Run `meson` to configure the build environment and then `ninja` to build
"cd" into the source folder, then
```bash
    meson builddir --prefix=/usr
```
```bash
    cd builddir
```
```bash
    ninja
```

To install, use `ninja install`, then execute with `io.github.elly_code.jorts`

```bash
    ninja install
```
```bash
    io.elly_code.jorts
```


### Appimage ?

Idk how to do that yet sorry



### DEB/RPM/idkstuff

Is there demand? I dont wanna bother with that...
For packagers: A tweak would be to have Jorts create a data directory instead of using its root.
You can remove the vala compiler windows flags in src/Services/Storage in check_datadir



