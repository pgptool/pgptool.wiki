At this moment installer for all operation system is not implemented. It would be great if you'll decide to [contribute](file:///home/sergeyk/_prj/pgptool.github.io/index.html#contribute) to this project and help implement this feature.

Feature requests are already registered:
* [Installer for MacOS](https://github.com/skarpushin/pgpvault/issues/36)
* [Installer for Linux](https://github.com/skarpushin/pgpvault/issues/35)

Automated installer is provided for Windows only. TBD: download link.

Both manual installation and automatic installation have common prerequisite -- Java Runtime Environment which can be easily downloaded from the official Oracle's site: https://java.com/en/download/.

Ok, now here are manual installation steps:


**Step 1**: Download zip file and unzip to the place where you want program to be. Download from here: TBD: ZipDownloadLink


**Step 2**: Determine how are you going to run application. 

If Java is installed correctly on your system you should be able to just double click on `pgpvaultgui-0.5.0.0.jar` file (version could be different). 

If java is not installed correctly you might need to locate `<path>javaw` and run command line `<path>javaw -jar pgpvaultgui-0.5.0.0.jar`. Obviously don't forget to substitute `<path>` with actual path to the `javaw` executable.

NOTE: Application is redistributed as a self-contained jar -- all dependencies are inside this file. But it's settings are stored in user home folder `~/.pgpvault`. Log can be found also in user home folder: '~/pgpvault-gui.log'


**Step 3**: Associate application with pgp, gpg, asc file types

To be done. If you know how to do it please share by adding comment to above feature requests.


**Step 4**: Add context menu item "Encrypt to PGP" to the operation system's file browser

To be done. If you know how to do it please share by adding comment to above feature requests.

