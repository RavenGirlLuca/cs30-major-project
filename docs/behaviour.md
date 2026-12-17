# Behaviour JSON

## Overview

The Behavior file is the most important part of your mod. It is what defines your Opponents name, Cover-Art, Background, Ingame Art, Music, Dialog, and most importantly, the Attacks and their order. 

The JSON file can be seperated into a few sagments:

- [Declarations](#declarations) (Name, Music, Background, etc...)
- [Dialog](#dialog) (Start and End)
- [Battles](#battles) (Seperated by Difficulties)

The Basic Structure for your Behaviour file might look like this.

```json
{
    "name" : "name",
    "coverName" : "coverName",
    "textName" : "textName",
    "sprite" : "sprite",
    "coverSprite" : "coverSprite",
    "faceSprite" : "faceSprite",
    "music" : "music",
    "background" : "background",
    "hasDialog" : true,
    "hadEndDialog" : true,
    "startDialog" : [
        "Dialog",
        "More Dialog"
    ],
    "endDialog" : [
        "Dialog",
        "More Dialog"
    ],
    "difs" : [
        {
            "dmg" : 1,
            "attacks" : [
                "Attack Behaviour"
            ]
        }
    ]
}
```

## Declarations

The Declarations section of your behaviour file consists of a set of named json files:

```json
{
    "name" : string, this is what shows up inside the battle,                   
    "coverName" : string, this is what shows up on the cover page,                 
    "textName" : string, this is what shows up during dialog,                      
    "sprite" : image, this is what shows up inside the battle,                     
    "coverName" : image, this is what shows up on the cover page,                  
    "textName" : image, this is what shows up during dialog,                       
    "music" : audio, this is the audio that plays during the fight,                
    "background" : image, this is what shows up behind the player during the fight,
}
```

## Dialog

The Dialog section of your behaviour file consists of 2 Booleans and 2 Arrays of Strings:

```json
{
    "hasDialog" : bool, if true, show startDialog at the start of the fight,
    "hadEndDialog" : bool, show endDialog at the end of the fight,  
    "startDialog" : arrayOfString, the dialog shown at the start, in order, 
    "endDialog" : arrayOfString, the dialog shown at the end, in order,     
}
```

## Battles

The Battles section of your behaviour file is the most complex part of your behavior file