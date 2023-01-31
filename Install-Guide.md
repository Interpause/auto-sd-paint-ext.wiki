This guide is primarily written for Windows users. However, development is done on a (Gentoo) Linux laptop, so Linux users should have a smooth setup. [@rexelbartolome](https://github.com/rexelbartolome) also made an installation video: <https://youtu.be/eCSIqJ5cmJs>

**NOTE**: Even if you have used a _another/previous Krita plugin_, you must follow [Installing the Extension](#installing-the-extension) below. Our APIs are very unlikely to be compatible.

## Installing AUTOMATIC1111's Fork

Follow the corresponding installation guide from AUTOMATIC1111's wiki:

- [Nvidia GPU](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Install-and-Run-on-NVidia-GPUs)
- [AMD GPU](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Install-and-Run-on-AMD-GPUs)
- [Apple](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Installation-on-Apple-Silicon)

## Installing the Extension

Download or clone this repository `https://github.com/Interpause/auto-sd-paint-ext` into the `extensions` folder within AUTOMATIC1111's `stable-diffusion-webui` repository. Make sure to add `--api` to `COMMANDLINE_ARGS` in `webui-user.bat` or `webui-user.sh`.

Afterwards, double click `webui-user.bat` as per normal to run it. You should notice a newly added tab, "auto-sd-paint-ext Guide/Panel" added to the webUI.

## Plugin Installation

[Download Krita](https://krita.org/en/download/krita-desktop/) and launch it. Minimally, Krita 5 is needed.

Afterwards follow the steps in the newly added webUI tab, "auto-sd-paint-ext Guide/Panel":

![image](https://user-images.githubusercontent.com/42513874/199502895-7fa3aa7c-3bd7-484f-be7a-a5ad41895068.png)

## Remote Use

The steps in the webUI tab are still applicable besides one key difference: you cannot symlink from a remote filesystem to your own. The Krita plugin files are located in [`frontends/krita`](https://github.com/Interpause/auto-sd-paint-ext/tree/main/frontends/krita). All that matters is that they are present in `pykrita` folder whether via copying or symlinking from a local clone of the repository. 

### Tips

- Remember to add the `--listen` flag to `COMMANDLINE_ARGS`.
- Change "Backend URL" under the Config tab to the ip address of your remote server.
  - If the remote is Windows try `ipconfig`. On Linux, try `ip a` or `ifconfig`.
- For remote use, while the extension will still auto-update, the Krita plugin will not auto-update anymore.

## Next Steps

- [Troubleshooting](https://github.com/Interpause/auto-sd-paint-ext/wiki/Troubleshooting)
- [Update Guide](https://github.com/Interpause/auto-sd-paint-ext/wiki/Update-Guide)
- [Usage Guide](https://github.com/Interpause/auto-sd-paint-ext/wiki/Usage-Guide)
