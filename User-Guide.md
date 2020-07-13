Quick guide to add **thumbnails**, **year** and **genre** info to your MegaSD menu.

You don't need to name your ROMs like the DB, or change the way you sort them. It matches ROMs automatically using CRC values.

## Windows

1. Download the [GameDbManagerMD.zip file](https://github.com/Terraonion-dev/GameDBManagerMD/releases/latest) from Terraonion's Github repo and extract the software into a folder

    a. If you are using the WIP SSDS3 pack download the SSDS3 tool [here](https://github.com/Terraonion-dev/GameDBManagerPCE/raw/master/Built/GameDbManagerPCE.exe)

2. Download the latest DB pack from our [releases](https://github.com/hugo19941994/megasd-db-generator/releases/latest) and extract the content of the zip file into the same folder as the GameDBManagerMD

    a. The WIP pack for the SSDS3 can be downloaded [here](https://github.com/hugo19941994/megasd-db-generator/releases/tag/2020-02-02)

[[images/1.png]]

[[images/2.png]]

3. Open the GameDBManager and convert the images to tiles (this might take a minute)

[[images/3.png]]

4. Scan Roms by selecting your SD card

[[images/4.png]]

### Troubleshooting

If your `.cue` files seem to get ignored check if you have hidden dotfiles in your SD card and delete them.


## macOS, Linux

[GameDBManagerMD was ported to golang by bodgit and works in multiple platforms](https://github.com/bodgit/megasd)

[I've recorded a short video executing these commands, in case someone finds it useful](https://asciinema.org/a/csTMLfQyP2m5OQYms0kbOrhbQ)

1. No pre-built binaries are available. Install go (e.g. [brew](https://brew.sh/) in macOS or your distro's package manager)
2. Download the tool: 

```
go get github.com/bodgit/megasd/...
```

3. Download the latest DB pack from our [releases](https://github.com/hugo19941994/megasd-db-generator/releases/latest)
4. Extract the zip file and import the DB: 

```
megasd import /path/to/db.xml
```

5. Scan your SD card (this can take a while):

```
# Just examples, your directory will probably be different

# macOS
megasd scan /Volumes/MEGADRIVE

# linux
megasd scan /dev/sdb1
```