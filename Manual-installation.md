At this moment installer for all operation system is not implemented. It would be great if you'll decide to [contribute](https://pgptool.github.io/#contribute) to this project and help implement this feature.

Feature requests are already registered:
* [Installer for MacOS](https://github.com/pgptool/pgptool/issues/36)
* [Installer for Linux](https://github.com/pgptool/pgptool/issues/35)

Automated installer is provided for Windows only.

Both manual installation and automatic installation have common prerequisite -- Java Runtime Environment which can be easily downloaded from the internet. I.e. https://github.com/corretto/corretto-17/releases/

Ok, now here are manual installation steps:


**Step 1**: Download zip file and unzip to the place where you want program to be. [Download](https://pgptool.github.io/#download) from the PGP Tool site.


**Step 2**: Determine how are you going to run application. 

If Java is installed correctly on your system you should be able to just double click on `pgptoolgui-0.5.0.0.jar` file (version could be different). 

If java is not installed correctly you might need to locate `<path>javaw` and run command line `<path>javaw -jar pgptoolgui-0.5.0.0.jar`. Obviously don't forget to substitute `<path>` with actual path to the `javaw` executable.

NOTE: Application is redistributed as a self-contained jar -- all dependencies are inside this file. But it's settings are stored in user home folder `~/.pgptool`. Log can be found also in user home folder: '~/pgptool-gui.log'
