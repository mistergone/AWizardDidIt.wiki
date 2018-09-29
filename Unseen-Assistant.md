The **Unseen Assistant** is a invisible, intangible, indefatigable being that can help a wizard achieve amazing and otherwise time-consuming tasks. Each wizard can only call forth a single Unseen Assistant, and that assistant can only perform a single task at a time.

The **Unseen Assistant** magical effects use signs to help guide the assistant because these effects are much more complex than simple Magic Spells and Magic Patterns.

# Unseen Architect
**Unseen Architect** allows the wizard to copy or move structures to another place in the world. By marking an area with two signs, the wizard defines the structure. Additional signs can inform the Unseen Assistant where to copy or move the structure.

## The Unseen Architect sign
To make a sign for **Unseen Architect**, you must create a sign that precisely reads `[UnseenArchitect]` in the first line, then sets a project name in the second line, and a command for the Unseen Assistant in the third line. Here's an example of a sign in-progress, with the project name `Example` and the command `point1`:

<img src="https://mistergone.github.io/AWizardDidIt/img/unseen-architect-sign-make.png" alt="Unseen Architect sign editing" width="400">


If the sign was created properly, the magic invoked will reformat it with colors, add your username as the 4th line, and it will look something like this:

<img src="https://mistergone.github.io/AWizardDidIt/img/unseen-architect-sign-done.png" alt="Unseen Architect sign when done" width="400">


## Marking an area for Unseen Architect
To mark the area to be copied or moved, signs for two points must be created. It doesn't matter the order or precise placement of the signs - so long as `point1` and `point2` signs are set up for the same project, the area between them (both horizontally and vertically) is defined as the structure.

The `point1` and `point2` signs exist outside the structure horizontally, so the structure falls in between them in the horizontal directions. In the image below, for example, the diamond blocks are inside the structure, but the redstone blocks are not:

<img src="https://mistergone.github.io/AWizardDidIt/img/unseen-architect-outline.png" alt="Unseen Architect outline example" width="600">

In the vertical (up and down) direction, the signs are even with the top and bottom of the structure. So, in the image above, the signs are on the same level, and the structure is 1 block tall. If we moved either of the signs up 1 block, then the structure would be two blocks tall (Y), but the same size in the north/south (Z) and east/west (X) directions.

Does that sound complicated? Wait until you get to how directions work for the `clone` and `move` commands! It's probably best to test it out a few times before you try to do a major project using Unseen Architect.

## Commands
**Important Note:** The project name is case-insensitive, so `example` and `Example` and `ExAmPlE` all refer to the same project. Project names can only include the letters A-Z and the numerals 0-9.
### `point1` and `point2`
These two commands will define the signs that outline the structure that will be copied or moved by the other commands. If you wish to remove a project, destroy both signs. If you want to change the structure of a project, just create a new `point1` or `point2` sign.

### `clone`
The `clone` command is how a structure can be copied to a new location. When cloned, the structure is placed diagonally from the point of the `clone` sign (making the sign a sort of "outside corner" for the structure), so a direction of `clone` is always set. If no direction is set, then `clone` will become `clone SE` (which means it will be copied to the south-east of the sign).

Vertically, the level of the sign is treated as the bottom of the structure, and the bottom layer of the structure will be placed at the same level as the sign, and then go up from there.

We recommend you think carefully about placement, pick the direction to copy the structure, and specify it in the command! The following commands can be used to specify the direction:

- `clone SE` (copy to the southeast)
- `clone NE` (copy to the northeast)
- `clone SW` (copy to the southwest)
- `clone NW` (copy to the northwest)

The orientation of the new structure will be the same as the orientation of the original (north will be north, etc). The Unseen Assistant will start building in the northwest corner of the new structure and builds southeast-*ish* from there.

#### How to use the clone sign
The `clone` sign itself doesn't do anything - once placed, it just kind of sits there. To make it work, you must use it in conjunction with the **Unseen Architect** Magic Pattern. In fact, before you place the `clone` sign, you'll first want to place a chest for the pattern, then place the sign on top of the chest. Here's an example:

<img src="https://mistergone.github.io/AWizardDidIt/img/unseen-architect-clone-sign.png" alt="Unseen Architect clone sign example" width="300">

When you invoke the **Unseen Architect** magic pattern, it will check the block above it to see if there's an appropriate `clone` sign and use that to tell the Unseen Assistant what to do. Here's the pattern to place in the chest:

<img src="https://mistergone.github.io/AWizardDidIt/img/unseen-architect-pattern.png" alt="Unseen Architect Magic Pattern" width="600">

That's **Soul Sand**, **Glowstone Dust**, and a **Glistening Melon** in the center. As with other Magic Patterns, once you're ready to invoke the magic, swing your **Magic Wand** at the chest!

#### But wait, there's more!
The chest is there for  an important reason - your Unseen Servant can't just make blocks out of thin air! To make the clone, you'll have to fill the remaining spaces of the chest with the blocks necessary to create the structure. If the chest doesn't have the item the Unseen Assistant needs, you'll get a message about that, and the Unseen Assistant will continue to build what it can.

If you need to fill the chest multiple times, not to worry! You can invoke the magic over and over again, and the items in the **Unseen Architect** pattern are not consumed. And, because the cost in Wizard Power is based on blocks copied, it doesn't cost any more Wizard Power to invoke it multiple times.

If the area where the new structure is to be placed is already full of blocks, the Unseen Assistant will break those blocks (if they don't match the structure) before placing the blocks that should be there. So watch for flying items! This means the Unseen Architect pattern can be used as a rudimentary digging tool, but note that the broken blocks won't be affected by Fortune, Silk Touch, etc, so it might not be how you want to mine!

### `move`
*The `move` command is not yet implemented.*

## Cost
Unseen Architect will cost 1 Wizard Power per 100 blocks copied (`clone`d), moved or broken. This is charged up front, so the Unseen Assistant needs the Wizard Power before it can get started.

## A word of warning
Currently, **Unseen Architect** is good at copying boring old blocks like dirt and cobblestone. When it comes to doors, beds, and other things, it is very bad at copying them. We're still working on figuring out how best to tell the Unseen Assistant what to do with these irregular blocks.