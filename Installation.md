As `ecso` is currently experimental and in early development, there aren't official binaries provided yet. You can install `ecso` from the nightly builds or from source by following the steps below.

## Nightly builds

You can access the CI builds to install both Haxe and Ecso. Browse the [list of runs](https://github.com/EcsoKit/ecso/actions), and pick up any build to see the available artifacts. Be aware that you must use Ecso with the associated Haxe build:

1. Download and install the right Haxe binaries for your os between `win64Binaries`/`win32Binaries`, `macBinaries`, and `linuxBinaries`.
2. Download `ecso` and run `haxelib install ecso.zip`.

Note: when build dependencies don't change from a run to another, you *should* be able to use the previous version of Haxe's artifacts with the newest version of Ecso.

## Building from source

#### 1. Setup Haxe for development

Please follow [these instructions](https://github.com/HaxeFoundation/haxe/blob/development/extra/BUILDING.md).

#### 2. Get `ecso` sources

```
$ cd path/to/dev/haxe/plugins/ecso
$ git clone https://github.com/EcsoKit/ecso.git
$ haxelib dev ecso .
```

#### 3. Build Haxe and `ecso`

Execute the following command from `path/to/dev/haxe`:
```
# On Unix
$ make PLUGIN=ecso plugin

# On Windows
$ make -f Makefile.win PLUGIN=ecso plugin && bash plugins/ecso/extra/arch.sh
```
This will build for your current OS only.

You can run this build command every time you edit `ecso`'s sources.

#### 4. Use `ecso` in your project

Add `-L ecso` to your compilation flags.