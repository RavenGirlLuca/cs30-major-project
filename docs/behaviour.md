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

The Battles section of your behaviour file is the most complex part of your behavior file. The Battles section could be seen as several layers, or stages. At the base is the "difs" JSON Object. each Object inside it represents a diffrent difficulty of your battle. Within each difficulty, there are 2 Variables, "dmg" and "attacks". dmg defines how much damage a single hit will do to the player. attacks is an array of objects that contains each attack in the order you want them to go at the player.

Each object inside attacks consists of several manditory variables:

```json
{
    "framesPerLoop" : int, how many frames before this attack repeats,
    "totalLoops" : int, how many loops of this attack before we switch to the next attack is the array,
    "emptyLoops" : int, how many empty loops you want after all the loops have ran out, used to naturally clear bullets, can be 0 to skip,
    "clearBullets" : bool, if true, clear all bullets off the screen when the attack is over,
    "bullets" : arrayOfObjects, whats bullets spawn every loop,
    "altBullets" : arrayOfObjects, whats bullets spawn every other loop,
    "indicators" : 2dArrayOfArraysOfInts&Strings, indicators on screen for next attack, plays during emptyLoops,
}
```

Bullets and AltBullets function identically besides AltBullets running every other loop:

```json
[
    {
        "bulletType" : str, type of bullet that spawns,
        "type" : str, how the bullets spawn,
        "amount" : int, how many bullets spawn, spaced evenly,
        "image" : str, image the bullets will use,
        "x1" : int, x position bullets will spawn from,
        "y1" : int, y position bullets will spawn from,
        "x2" : int, x position bullets will spawn to, forming a sort of line from x1 to x2,
        "y2" : int, y position bullets will spawn to, forming a sort of line from y1 to y2,
        "sdist" : int, how long a special bullet type needs to travel before something happens, example, how long until a bomb explodes,
        "vel" : int, how fast the bullets move,
        "minAng" : int, the smallest angle a bullet can be facing, angles spread evenly amongst bullets,
        "maxAng" : int, the largest angle a bullet can be facing, angles spread evenly amongst bullets,
        "siz" : int, the size of a bullet,
        "curve" : int, how heavily a bullet curves while moving, can be 0 to have no curve
        "paramater1" : int, used by some special bullet types, use 0 if the bullet type doesnt call for it,
        "paramater2" : int, used by some special bullet types, use 0 if the bullet type doesnt call for it,
        "paramater3" : int, used by some special bullet types, use 0 if the bullet type doesnt call for it,
    },
    {
        "^^^ identical to above ^^^"
        "use more objects to spawn more bullet patterns per loop"
    }
]
```

As of version "0.4.1-BETA" there are 2 bullet types:

- "normal" Normal bullets have no special properties
- "bomb" Bomb bullets explode into shrapenal bullets half the size of the bomb bullet once they have travel the distance defined in "sdist". the shrapenal always points towards the player. the amount of shrapenal is defined by this formula "floor(lerp(4,10,player.dif/5))"

As of version "0.4.1-BETA" there are 3 spawn types:

- "normal"
    - x  = lerp(x1, x2,((i + 1) / amount));
    - y  = lerp(y1, y2,((i + 1) / amount));
    - angle = (((maxAng - minAng) / amount) * i) + minAng;
    - specialX = (Math.cos(radians(ang)) * sdist) + x;
    - specialY = (Math.sin(radians(ang)) * sdist) + y; 
- "moveSpawn"
    - x  = lerp(x1 + (currentLoop * paramater1), x2 + (currentLoop * paramater1), ((i + 1 ) / amount));
    - y  = lerp(y1 + (currentLoop * paramater2), y2 + (currentLoop * paramater2), ((i + 1 ) / amount));
    - angle = (((maxAng - minAng) / amount) * i) + minAng;
    - specialX = (Math.cos(radians(ang)) * sdist) + x;
    - specialY = (Math.sin(radians(ang)) * sdist) + y;
- "rotate"
    - x  = lerp(x1, x2, ((i + 1 ) / amount));
    - y  = lerp(y1, y2, ((i + 1 ) / amount));
    - angle = ((((maxAng - minAng) / amount) * i) + minAng) + (currentLoop * paramater3);
    - specialX = (Math.cos(radians(ang)) * sdist) + x;
    - specialY = (Math.sin(radians(ang)) * sdist) + y;

## Example

TEST

<audio controls preload="metadata">
  <source src="/docs/_static/which_brand_of_mustard_shall_i_buy.ogg" type="audio/ogg">
  Your browser does not support the audio element.
</audio>

<audio controls preload="metadata">
  <source src="/_static/which_brand_of_mustard_shall_i_buy.ogg" type="audio/ogg">
  Your browser does not support the audio element.
</audio>