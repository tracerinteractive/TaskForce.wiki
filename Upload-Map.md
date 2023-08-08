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
> You can have more than one map in a single project, so the map name is required.

```
upload [ItemID] <MapName> <ProjectFolder>
```

To upload a **NEW MAP** use the command as follows:

![New Upload](https://github.com/tracerinteractive/TaskForce/assets/43829991/9fb07082-6091-4de0-82c9-cc729f086b95)

To upload an **EXISTING MAP** use the command as follows:
> You can learn how to find your *item ID* in the [instructions](#workshop-items) below.

![Existing Upload](https://github.com/tracerinteractive/TaskForce/assets/43829991/87dd897b-16e4-46cb-8d9a-592878ba99b5)

After the command is executed you should see the following output in the console:

![Upload Command](https://github.com/tracerinteractive/TaskForce/assets/43829991/7995dd74-45da-4612-a7ab-a2e718e29d3a)

This process will cook, pack, and upload. Once complete you should see this in the console:
> You can write down your *item ID* now if you don't want to find it later.

![Workshop Done](https://github.com/tracerinteractive/TaskForce/assets/43829991/4d5c16d6-309a-4e37-901b-9fe70a217663)

The other *item IDs* are reserved for dedicated servers (and only around 10% of the size).
> You can ignore the *item IDs* for Windows Server and Linux Server.

#### Workshop Items
The *item ID* of your workshop map can be found in the URL of the page.

![Item ID](https://github.com/tracerinteractive/TaskForce/assets/43829991/29322e76-f249-4721-90b7-296efea9c183)

To find the page of your workshop map go to your Steam profile.

![Steam Menu](https://github.com/tracerinteractive/TaskForce/assets/43829991/7f972745-9adc-4b20-a1e7-89d181da2a7c)

Then click on the *Workshop Items* section.

![Steam Profile](https://github.com/tracerinteractive/TaskForce/assets/43829991/44ae5d03-544f-464e-88a6-0b4258b72bcf)

The workshop maps you've uploaded should be listed.

![Workshop Items](https://github.com/tracerinteractive/TaskForce/assets/43829991/5b6a6896-7fdb-488f-9ada-2dfa5212b468)

Now the address bar in your Steam client should have your *item ID*.
> This is only accessible in Steam. If using the website the URL is already in your browser.

![Address Bar](https://github.com/tracerinteractive/TaskForce/assets/43829991/64b0b5d8-7efb-45f0-af9c-00f54b3a8506)

Or you can right-click on the background of the page and *Copy Page URL*.

![Page URL](https://github.com/tracerinteractive/TaskForce/assets/43829991/0c9252fd-c361-4eaf-baeb-68d895b08b55)