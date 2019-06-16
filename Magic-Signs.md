# The Magic Signs

**Magic Signs** are specially named Signs that can be used to invoke the magical powers of Wizardry! Creating a **Magic Sign** is as simple as entering the correct name in the top line, and using a **Magic Sign** is as simple as swinging a **Magic Wand** at one!

## Wizard Elevator
[Added in 1.2.0] **Wizard Elevator** allows a Wizard to move up and down between floors of a structure.

To create a **Wizard Elevator** Magic Sign, simply create a wall sign (it must be a wall sign!) and set the first line as `[WizardElevator]` (exactly). To make it function, however, another **Wizard Elevator** sign must be set somewhere directly above or below this sign (at the same X and Z coordinates, that is). Also, ensure there is enough clearance for a Wizard to land - the sign should be one block off the ground (the block directly below it should be air), and there must be a solid block (two blocks below the sign) for the Wizard to stand on.

The use a **Wizard Elevator** sign, swing your wand at it. This will transport you up to the next highest **Wizard Elevator** sign, if a safe one can be found. If you crouch (sneak) and swing your wand at the **Wizard Elevator** sign, you will be transported down to the next lowest **Wizard Elevator** sign. The magic of the **Wizard Elevator** can even safely transport you through solid blocks without suffocating! 

**Safety note:** Wizard Elevator will not send you to the next destination if it detects any dangerous blocks (lava, fire, etc) in between you and your destination.

## Unseen Architect
[Changed to a MagicSign in 1.2.0] By invoking your Unseen Assistant, you can copy or move an existing structure in another location! The mechanics of this are explained fully on the **[Unseen Assistant page](https://mistergone.github.io/AWizardDidIt/Unseen-Assistant)**, including the pattern for **Unseen Architect**.