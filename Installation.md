As `ecso` is currently experimental and in early development, there aren't binaries provided yet. You can install `ecso` from source by following the steps below.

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

# On Windows 64
$ make -f Makefile.win PLUGIN=ecso plugin && cd */ecso/cmxs && rm -r *64 ; mv -T Windows Windows64 ; cd ../../..

# On Windows 32
$ make -f Makefile.win PLUGIN=ecso plugin && cd */ecso/cmxs && rm -r *32 ; mv -T Windows Windows32 ; cd ../../..
```
This will build for your current OS only.

You can run this build command every time you edit `ecso`'s sources.

#### 4. Use `ecso` in your project

Add `-L ecso` to your compilation flags.