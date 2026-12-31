# Example

## Overview

If youve read through all previous documents up to this point, you should be ready to make your first actual mod. This section is here to provide some extra guidence so you know what a complete mod might look like.

## Assets

First, well start with our assets, As stated in [File Structure](structure.md) Our mod will contain images and music.

![https://opengameart.org/content/2d-animated-pixelate-character-clarice-the-noctural-creature-hunter](../_static/clarice.png)

![https://opengameart.org/content/pixel-bullet](../_static/bullet.png)

<audio controls preload="metadata">
  <source src="../_static/music.ogg" type="audio/ogg">
  Your browser does not support the audio element. https://opengameart.org/content/which-brand-of-mustard-shall-i-buy
</audio> 

We will be naming our mod "exampleMod", and we will place our assets inside "src"

![File Structure At This Stage](../_static/Screenshot_20261231_162807.png)

We will now make a manifest file and a cover photo (which will be the same as my enemy photo)

![File Structure At This Stage](../_static/Screenshot_20261231_163807.png)

```json
[
  "exampleBullet.png",
  "exampleEnemy.png",
  "exampleMusic.ogg",
  "exampleMod.json" this will exist soon
]
```