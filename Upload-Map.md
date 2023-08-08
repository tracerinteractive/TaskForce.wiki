* [:warning: Validate Content](#validate-content)
* [Set Map Name/Description](#map-name-description)
* [Restrict Game Modes](#supported-game-modes)

To upload a map to the workshop you must boot the game in `-workshop` mode.
> There is a `TaskForceWorkshop.bat` launch script in your project folder.

![Workshop Launcher](https://github.com/tracerinteractive/TaskForce/assets/43829991/17bce412-0c78-452b-96bd-4dd3dad704c3)

This launches the game in *workshop mode* which is a windowed mode with only a console.
> Your graphics settings when resizing the window will not overwrite your in-game settings.

![Workshop Mode](https://github.com/tracerinteractive/TaskForce/assets/43829991/435fa1b1-8181-48fb-8f1e-9d8341474a48)

The `upload` console command is used to upload a new or existing map to the workshop.

```
upload [ItemID] <MapName> <ProjectFolder>
```

To upload a **NEW MAP** use the command as follows:

![New Upload](https://github.com/tracerinteractive/TaskForce/assets/43829991/9fb07082-6091-4de0-82c9-cc729f086b95)

To upload an **EXISTING MAP** use the command as follows:
> You can learn how to find your item ID in the [instructions](#workshop-items) below.

![Existing Upload](https://github.com/tracerinteractive/TaskForce/assets/43829991/87dd897b-16e4-46cb-8d9a-592878ba99b5)

#### Workshop Items
The *item ID* of your workshop item can be found in the URL of the page.