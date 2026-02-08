# Troubleshooting tips

If you are having issues, please enable debugging to collect a debug log. The log might tell you what the problem is. If you want to file a bug, please attach an error log.

To enable logging, add `-debug` after `spout2pw.sh`, like this (for Steam):

`~/spout2pw/spout2pw.sh -debug %command%`

You will find the debug log in your home directory, named **steam-****.log**. If you are using Steam Flatpak, the log will be in **~/.var/app/com.valvesoftware.Steam/steam-****.log** instead.

# Error messages

## Missing Vulkan (device or instance) extension

This means your GPU driver is missing a feature that is required for Spout2PW to work. In some cases, this can be resolved by updating your driver or changing the configuration.

### Missing Vulkan device extension: VK_EXT_external_memory_dma_buf

If you have an Nvidia card and are using the Nvidia proprietary drivers, you need to enable the `modeset` parameter. Some distros like Arch Linux and Fedora Linux enable it by default, but not all do.

To check whether it's enabled, run this in a terminal:

```
sudo cat /sys/module/nvidia_drm/parameters/modeset
```

This should say `Y`. If you see `N` instead, you need to enable it and then reboot.

For Ubuntu/Debian based distros:

```
echo 'options nvidia-drm modeset=1' | sudo tee /etc/modprobe.d/nvidia.conf                                                                                                                                                                                                          
sudo update-initramfs -u -k all
```

For other distributions, please check your distribution documentation.

### Missing Vulkan device extension: VK_EXT_image_drm_format_modifier

This probably means you are using an old AMD card (GCN4 or older). The drivers [do not support this yet](https://gitlab.freedesktop.org/mesa/mesa/-/issues/5882). You will have to wait until this is supported, or use a newer GPU.

AMD GCN5 and newer GPUs (RX Vega, 4-digit RX, or any Ryzen APU) are supported.