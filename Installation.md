`ecso` is currently experimental and doesn't provide binaries yet. For now, you will have to build the project from source by following the steps below.

# Build Instructions

As `ecso` is a compiler plugin, you have to use Haxe from source. To setup Haxe for development, please follow [these instructions](https://github.com/HaxeFoundation/haxe/blob/development/extra/BUILDING.md).

Then run the following:
```
$ cd path/to/dev/haxe/plugins/ecso
$ git clone https://github.com/EcsoKit/ecso.git
$ haxelib dev ecso .
```
And finally, run the build command from the Haxe directory:
```
# On Unix
$ make PLUGIN=ecso plugin

# On Windows
$ make -f Makefile.win PLUGIN=ecso plugin
```
(This will build for your current OS only.)

To use `ecso` in a Haxe project, simply add `-L ecso` to your compilation flags.