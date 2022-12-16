# Characters/Portraits
## Files needed
The Character portrait .png AND .xml files.

![](https://camo.githubusercontent.com/e6b7058ff88b25f8a8dec92e27794f2490445e8df90abb5447a4d9357551e809/68747470733a2f2f692e696d6775722e636f6d2f6a74584b5261542e706e67)

Doing the Portrait
Go into the Main Menu and Press 7 to Open the Editors Master Menu.

(This is the Main Menu, just in case you don't know what that means.)
![imagen_2022-12-16_234548464](https://user-images.githubusercontent.com/99614368/208201128-db26adbe-fa12-4d94-9256-bb0c767b04c3.png)

Then select "Dialogue Portrait Editor".

Once you're in, this is what you should be seeing:

![](https://camo.githubusercontent.com/12b4992b7727360876c324835cc32c629dd3f8c06621e951d9fd3aa63efd3164/68747470733a2f2f692e696d6775722e636f6d2f6e6c576c4e70702e706e67)

Fill the fields and add the animations you want.

After that, save your new Dialogue Portrait JSON file on `mods/images/dialogues/`

You now should be ready to do your Dialogue.

## Dialogues
Open the Editors Master Menu and select "Dialogue Editor".

![](https://camo.githubusercontent.com/b15265c723bb7d9e52546127a8a79d03d5d70c01eeb4f8bc61fde8775f775560/68747470733a2f2f692e696d6775722e636f6d2f50766f574d56732e706e67)

Just read the texts at the upper part of the screen, which explains how to use the Editor.

Fill the fields as you wish, then save the dialogue.json file it generates in the same folder as your Song's charts.

## Playing your Dialogue (on LUA/Downloaded Build)
[Click here to download this script (drop it in your Song's charts folder).](https://cdn.discordapp.com/attachments/866856727621795850/890335034786062336/script.lua)

## Playing your Dialogue (on Source Code)
Go into source/PlayState.hx and search for this line:

![](https://camo.githubusercontent.com/4c38b53f033e0fa5a4f4eb823d50d039d48f0184f603a2dd0d2c585db4c927cd/68747470733a2f2f692e696d6775722e636f6d2f52726367557a762e706e67)

Now change it to this (Obviously replacing the "your-song-name" to... Your song's name):

![](https://camo.githubusercontent.com/3aa6ee1987edb85dda087275a8aa2a13939e84bd127411ff8579da9d6f498fa3/68747470733a2f2f692e696d6775722e636f6d2f6a6a53367a47422e706e67)

Compile your build and you should be ready to go!