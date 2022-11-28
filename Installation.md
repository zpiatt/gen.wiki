# Universal Install
## Latest Release
1. Download the latest release.
   * https://github.com/membersincewayback/gen/releases/latest
2. Run `make install` inside the script directory to install the script.
   * **MacOS**: `make PREFIX=/usr/local install`
   * **Haiku**: `make PREFIX=/boot/home/config/non-packaged install`
   * **OpenIndiana**: `gmake install`
   * **MinGW/MSys**: `make -i install`
   * **NOTE**: You may have to run this as root.

## Latest Git Master (Bleeding Edge)
1. Git clone the repo.
   * `git clone https://github.com/membersincewayback/gen`
2. Change working directory to gen.
   * `cd gen`
3. Install gen using the Makefile.
   * `make install`
   * **MacOS**: `make PREFIX=/usr/local install`
   * **Haiku**: `make PREFIX=/boot/home/config/non-packaged install`
   * **OpenIndiana**: `gmake install`
   * **MinGW/MSys**: `make -i install`
   * **NOTE**: You may have to run this as root.

**NOTE**: Generate can be uninstalled easily using `make uninstall`. This removes all of files from your system.

**NOTE**: You can run gen from any folder on your system, all the makefile does is move the files to a "sane" location. The Makefile is optional.