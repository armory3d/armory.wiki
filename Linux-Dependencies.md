For the compilation to succeed you might need to install some additional packages. For Debian/Ubuntu based distributions this typically looks like:
```
sudo apt install make
sudo apt install clang
sudo apt install libxinerama-dev
sudo apt install libxrandr-dev
sudo apt install libasound2-dev
sudo apt install libxi-dev
sudo apt install mesa-common-dev
sudo apt install libgl-dev
sudo apt install libxcursor-dev
sudo apt install libvulkan-dev
sudo apt install libgtk-3-dev
sudo apt install libudev-dev
```

For Fedora and similar based systems:
```
sudo dnf install make
sudo dnf install clang
sudo dnf install libXinerama-devel
sudo dnf install libXrandr-devel
sudo dnf install alsa-lib-devel
sudo apt install libXi-devel
sudo dnf install mesa-libGL-devel
sudo dnf install libXcursor-devel
sudo apt install vulkan-devel
sudo dnf install gtk3-devel
sudo dnf install libstdc++-static
sudo dnf install libudev-devel
```
