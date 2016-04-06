The prerequisites:

- devkitARM (presumably with libctru, picasso and such)

- *Somewhat optional:* portlibs listed [here](https://github.com/Cruel/scummvm/blob/e2b9572a83badb7084f5b54e1a7e108af8e327f6/configure#L2747). Many of these can potentially be disabled by making them equal to `no`. And by "portlib", I mean library compiled for usage on the 3DS.

To compile:

- `./configure --host=3ds`

- `make`

**Warning**: This will include *all* game engines by default and will likely be too massive to run on the 3DS. Until dynamic modules are figured out, you should configure engines like this:

`./configure --host=3ds --disable-all-engines --enable-engine=scumm-7-8,myst,riven,sword1,sword2,sword25,sci,lure,sky,agi,agos`

#### Important

There may be errors during the linking process because the configure script didn't properly define flags, you may need to modify line 6 of `config.mk` as follows:

`LIBS += -lcitro3d -lctru -lm  -lvorbisidec `**`-logg`**` -lmad  -ljpeg  -lpng -lz  -lz -lfreetype `**`-lpng`**`