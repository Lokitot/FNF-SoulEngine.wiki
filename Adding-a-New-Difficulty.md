_On this Example, i will be adding a new difficulty called "Crazy", all charts for this difficulty should end with "-crazy"._

**For adding a new Difficulty in Source you should either:**

# Method 1 (Both Lua and Source code)
## Open the Master Editor Menu
Press 7 on the Main Menu and select the Week Editor.

![](https://camo.githubusercontent.com/05411a2e5b96674f8f3e5c9427aa5fea6954ce1d264c7bd45139854059f4b400/68747470733a2f2f692e696d6775722e636f6d2f4c4c46566e686e2e706e67)


Go to the "Other" tab and write your difficulties names under "Difficulties".

![](https://camo.githubusercontent.com/7438a94e050d163705e8404370075fe59b7a98260f518c73a772c18e6591f961/68747470733a2f2f692e696d6775722e636f6d2f7070764f504a6a2e706e67)

Save your week and you should be almost ready to go! Skip Method 2 of this tutorial page and go to "Files needed".

# Method 2 (Source code-only)
## Adding to the list
This is probably the easiest part. Our difficulty will be called `Crazy`, and the chart suffix will be `-crazy`

Open CoolUtil.hx inside source/, right at the start, you will see this array:

![](https://camo.githubusercontent.com/c3b33405a4b92cefd30ad8bca90adbe44d5a8fde7344ccde7b2f2dc43e90fdab/68747470733a2f2f692e696d6775722e636f6d2f716a7a743276472e706e67)

So... add your new difficulty to it, like this.

![](https://camo.githubusercontent.com/f04f145ac02b8f116ddb6790830b419a4d09a222e7bad4e3f86f6525b93e51e6/68747470733a2f2f692e696d6775722e636f6d2f626748434859462e706e67)

## Files needed

You will need the difficulty image for the Story mode menu, and you're also gonna have to do the Crazy difficulty chart to all songs. Here's my Crazy difficulty image for an example:

![](https://camo.githubusercontent.com/1ea22eca9f01ec3855944f68a0c907911752d3297168d95fa220c66e7b7f3095/68747470733a2f2f692e696d6775722e636f6d2f6d7661736579592e706e67)

Put this image inside `assets/preload/images/menudifficulties/` with it being named `crazy.png` and we're ready to go! If you've done everything alright, it should be in and working properly!

![](https://camo.githubusercontent.com/08f1ac31cce64dee8a2672b46056c7645f3259abc0926754950f76aff79b98a2/68747470733a2f2f692e696d6775722e636f6d2f4d447a503150462e706e67)

![](https://camo.githubusercontent.com/6528c871277b08994b3aad103f9987f48c7a42e030205890733141878a99e8da/68747470733a2f2f692e696d6775722e636f6d2f714859376265552e706e67)