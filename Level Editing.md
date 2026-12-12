# 1. Introduction to level editing

ReLunacy might look a bit disconcerting at a first glance. It is recommended to follow the [**ReLunacy Tour**](./EditorTour.md) wiki page before proceeding, to know all the tools ReLunacy offers.

**ReLunacy offers several layers of level editing:** From moving entities to adding new, as well as editing their fields/`pVars`. This guide will go through every steps of each layer. The first will be basic level modifications.



# 2. Level Editing

## 2.1. Basic level edition

We will be using 3 tools essentially for level editing: Position, Rotation and Scale tools.

### 2.1.1. Create a Project

Click `File > New Project`, then enter the basic info of your project:

- **Project Name** (`[a-zA-Z0-9_- .?!]`), by default the game's PS ID (NPXX0000 or BCXX0000 smth like that)

- **Project Location** (Will create a child folder for the project) will store the project info, the editions, and newly imported models, textures and other various items.

- **Game Folder** (takes by default the latest path loaded in the `Game Browser`). Note that projects are <ins>game-specific</ins>.

Then press **`Create`**.

![](./media/create%20project.png)

Once your project is created, you will now be able to **save edits** in the project without touching your copy of the game. The original game files are hashed to know which ones are genuine so ReLunacy will never delete the pristine game files when installing or uninstalling mods.

Now, let's open a level in your project using `File > Game Browser`. It will use the project's game path by default. **Levels from a different game than the project's level won't be saved.** In this example, we're loading **`space_sector_1`** in **Ratchet & Clank: A Crack In Time**.

![](./media/Load%20level.png)

### 2.1.2 Move, rotate and resize objects

You can move objects around by **clicking an object**, then using the **Move** tool in the toolbar at the bottom, then **drag the arrows** to move the object around.

Hold `[CTRL]` and click objects to **add or remove objects from selection**.

Hold `[SHIFT]` and click objects to **add objects to selection only** (Avoids accidental unselection)

Hold `[CTRL]` **while dragging any tool** to **snap them** (configurable, absolute absolute, or relative snap)

Hold `[ALT]` with the **Move** tool while **dragging the center of the gizmo** to move the **object's origin** to the **nearest surface**

Hold `[CTRL]+[ALT]` with the **Move** tool while **dragging the center of the gizmo** to move the **object** to the **nearest surface** using its **surface or collision as contact surface** (configurable). A tick also allows to make the object always be upwards or make the object always normal to the surface it is dragged on.



# Level Creation

This is not yet supported by ReLunacy.
