The prerequisites:

- devkitARM (presumably with libctru, picasso and such)

- citro3d

- *Somewhat optional:* portlibs listed [here](https://github.com/Cruel/scummvm/blob/e2b9572a83badb7084f5b54e1a7e108af8e327f6/configure#L2747). Many of these can potentially be disabled by making them equal to `no`. And by "portlib", I mean library compiled for usage on the 3DS.

To compile:

- `./configure --host=3ds`

- `make`

Additionally compile to specific formats to be used on the 3ds:

- `make scummvm.3dsx`

- `make scummvm.cia`

**Warning**: This will include *all* game engines by default and will likely be too massive to run using the *.3dsx format. Until dynamic modules are figured out, you should configure engines like this:

`./configure --host=3ds --disable-all-engines --enable-engine=scumm-7-8,myst,riven,sword1,sword2,sword25,sci,lure,sky,agi,agos`
