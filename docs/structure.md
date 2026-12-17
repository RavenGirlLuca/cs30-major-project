# Mod Structure

## Overview

A TotPW mod exists as a single folder within the mod database Github Repo, that can be called and downloaded from the mod menu in game.
All mods are declared inside the index.json file in the root of the Repo with their ID. All mod folders exist inside the mods folder with the same name as their ID (No 2 mods can share an ID, please be aware of that when naming your mod, the ID is not visible in game).

A mod consists of several files:

- A [manifest.json](#manifestjson) File
- A [cover.png](#coverpng) File
- A [src](#src-folder) Folder
  
Within the source (src) folder, there are several files:

- [Images](#images)
- [Audio Files](#audio)
- A [.json File containing the Mods Behaviour](#behavior-json)

## manifest.json

The manifest.json file is a fundamental file within the mod, being what declares what files inside the source folder should and shouldn't be loaded into the game when the mod is loaded. The file is required to be named manifest.json, any other name will NOT be loaded.

The files structure will look similar to this.

```json
[
    "image.png",
    "audio.ogg",
    "behavior.json"
]
```

You are not limited to just one image, audio, or behaviour file inside your mod, you may add as many as you wish.

## cover.png

The cover.png file is a fundamental file within the mod, it is automatically loaded when the game opens, and is drawn alongside your mods name and description when viewing your mod inside the in-game database. The file is not required to be named cover.png, as long as you declare it properly inside the index.json file.

## SRC Folder

The source folder is what contains your mods actual content, like the images it uses, music it plays, and its behaviour files. the folder is required to be named src, otherwise manifest.json wont be able to find your mods content.

### Images

Images should be placed inside the source folder. Images will be loaded into memory with the same name as its file name excluding the extension. An image can be called as the Cover-Art for your battle, as the enemies image, for projectiles, or for the backgroud.

### Audio

Audios should be placed inside the source folder. Audios will be loaded into memory with the same name as its file name excluding the extension. Currently, audios will only play for the BG music during the fight.

Audio currently only supports .ogg, .wav, and .mp3 currently, any other formats will not be loaded into memory. if you need to use a diffrent format contact me and I will add it to the list of accepted formats 

### Behavior JSON

See the [Behavior JSON](behaviour.md) for details