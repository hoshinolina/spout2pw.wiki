# Spout2PW: Spout2 on Linux bridge

No more green screens, no more UI overlays! Use Spout2 output with Windows apps running in Proton, and send the video directly to OBS.

https://github.com/user-attachments/assets/b6f4f5a3-518c-4c20-b3e7-af96a523c75d

## Support

If you like this tool, please help support my work!

[![Github-sponsors](https://img.shields.io/github/sponsors/hoshinolina?label=Sponsor&logo=GitHub)](https://lina.yt/sponsor)
[![Ko-Fi](https://shields.io/badge/ko--fi-Tip-ff5f5f?logo=ko-fi)](https://lina.yt/kofi)

## Installation

You need to install Spout2PW (the Proton/Wine part) and OBS-PWVideo (the OBS plugin).

Grab the latest Spout2PW tarball from the [releases page](https://github.com/hoshinolina/spout2pw/releases) and extract it somewhere. Since Steam, Proton, etc. usually run in a runtime/sandbox, this should be somewhere accessible, such as your home directory.

For OBS-PWVideo, follow these instructions depending on your distro/environment:

### OBS Flatpak users

Grab the file ending in **.flatpak** from the [obs-pwvideo releases page](https://github.com/hoshinolina/obs-pwvideo/releases). [Direct link](https://github.com/hoshinolina/obs-pwvideo/releases/download/0.1.1/com.obsproject.Studio.Plugin.OBSPWVideo-0.1.1-stable.flatpak)

Then install it with:

    flatpak install ./com.obsproject.Studio.Plugin.OBSPWVideo-0.1.1-stable.flatpak

This will be released on Flathub Soon™ to make this easier.

### Fedora users

The plugin is available as a package called `obs-studio-plugin-pwvideo`. Just install it with your favorite package manager frontend, or:

    dnf install --refresh obs-studio-plugin-pwvideo

### Other distros

You can try the binary package from the [obs-pwvideo releases page](https://github.com/hoshinolina/obs-pwvideo/releases), or build it yourself manually.

## Usage

Spout2PW works with either [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) to run apps outside of Steam, or with Steam itself.

Currently supported Wine/Proton versions:

* Proton 10 Experimental (Valve)
* GE-Proton 10-29 or newer

Spout2PW requires features only available in Proton 10+ and Wine 11+. Older versions will not be supported. Wine 11+ support is not yet done but is planned.

### With umu-launcher

Prefix the spout2pw launcher script to `umu-run`, like this:

    .../path/to/spout2pw-version/spout2pw.sh umu-run your-favorite-app.exe

You can use the usual umu-launcher environment variables.

### With Steam

1. Under the game/app you want to run, go to the gear icon → **Properties**.
1. Under **Compatibility**, tick **Force the use of a specific Steam Play compatibility tool** and select one of the supported Proton versions from the list above (you probably want **Proton Experimental** unless you have installed something else).
1. Under **General**, change the launch options to:

    `.../path/to/spout2pw-version/spout2pw.sh %command%`

The simply launch the app/game.

### Connecting the stream

Once your app is running under spout2pw, launch OBS and add a **PipeWire Video** source to your scene.

You currently need to connect the source manually to the spout2pw stream. To do this, use a tool such as [qpwgraph](https://github.com/rncbc/qpwgraph) (available as a package on most distros and [on Flathub](https://flathub.org/en/apps/org.rncbc.qpwgraph)).

Open up qpwgraph and find the video output and input nodes (they will have teal colored nodes). Then, drag from the **output_1** port to the **input_1** port to connect them. To make the connection persist when either the Spout2 source or OBS are restarted, click the **Activated** button in the toolbar.

That's it! You should now see your Spout2 video in OBS.

## Planned improvements

* Source selection in obs-pwvideo so you don't need to connect the stream manually in qpwgraph
* Proper multi-gpu/hybrid graphics support

## App-specific hints

* To make transparency work properly in VTube Studio, use the Color Picker background, set the color to fully black, and enable the "Transparent in capture" toggle.

## Known issues

* Steam Flatpak is not supported yet (see #10 and #13)
* Resizing/restarting the Spout2 stream is currently flaky. It works most of the time, but it can crash spout2pw or even OBS.
* Hybrid graphics isn't properly supported yet. You have to run both OBS and the Spout2 app on the same GPU (it might or might not work if you don't).
* Hybrid graphics with the NVidia proprietary driver and another GPU is likely completely broken. Please use NVK if you want to use hybrid graphics with an NVidia card.

